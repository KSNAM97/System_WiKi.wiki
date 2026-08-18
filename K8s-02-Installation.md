# 쿠버네티스 설치

> Docker 설치, kubeadm을 이용한 K8s 클러스터 구성, CNI(Flannel) 설치, 워커 노드 조인

## 클러스터 구성 도구

| 도구 | 설명 | 주요 용도 |
|------|------|---------|
| **kubeadm** | 공식 클러스터 생성/관리 도구 | 학습, 온프레미스 직접 구성 |
| **kubespray** | Ansible 기반 자동화 배포 | 기업 환경, HA 구성 |

## CNI (Container Network Interface)

Pod 간 통신을 가능하게 하는 네트워크 플러그인 규격이다. 쿠버네티스 자체는 네트워크 기능을 직접 제공하지 않으며 CNI 플러그인이 실제 동작을 담당한다.

| CNI | 특징 |
|-----|------|
| **Calico** | BGP 기반, NetworkPolicy 강력, 기업용 |
| **Flannel** | 단순, 학습·테스트용, 설정 쉬움 |
| **Cilium** | eBPF 기반, 고성능, 최신 인프라 |
| **Weave Net** | 자동 암호화, 중소규모 클러스터 |
| **Canal** | Calico + Flannel 조합 |

---

## 실습 환경 구성

| 역할 | Hostname | IP |
|------|----------|----|
| Control Plane | k8s-master | 192.168.10.100 |
| Worker Node 1 | k8s-worker1 | 192.168.10.101 |
| Worker Node 2 | k8s-worker2 | 192.168.10.102 |

---

## Docker 설치 (모든 노드)

```bash
# 1) 기존 Docker 패키지 제거
dnf remove -y docker docker-client docker-client-latest docker-common \
  docker-latest docker-latest-logrotate docker-logrotate docker-engine

# 2) 필수 도구 설치
dnf install -y yum-utils device-mapper-persistent-data lvm2

# 3) Docker 공식 Repository 추가
dnf config-manager --add-repo https://download.docker.com/linux/rhel/docker-ce.repo

# 4) Docker Engine 설치
dnf install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin

# 5) 서비스 시작 및 자동 시작 설정
systemctl start docker
systemctl enable docker
systemctl status docker

# 6) 동작 확인
docker version
docker run hello-world
```

---

## STEP 1. 공통 사전 준비 (마스터, 워커 모두)

```bash
# 1-1) hostname 설정
hostnamectl set-hostname k8s-master    # 마스터
hostnamectl set-hostname k8s-worker1   # 워커1
hostnamectl set-hostname k8s-worker2   # 워커2
exec bash

# 1-2) /etc/hosts 등록 (모든 노드)
cat <<EOF >> /etc/hosts
192.168.10.100  k8s-master
192.168.10.101  k8s-worker1
192.168.10.102  k8s-worker2
EOF

# 1-3) 시스템 업데이트
dnf update -y && reboot

# 1-4) Swap 완전 제거
swapoff -a
wipefs -a /dev/dm-1          # 스왑 파티션에 맞게 조정
# /etc/fstab에서 swap 행 주석 처리

# 1-5) 방화벽 및 SELinux 비활성화
systemctl stop firewalld && systemctl disable firewalld
setenforce 0
sed -i 's/^SELINUX=enforcing/SELINUX=disabled/' /etc/selinux/config

# 1-6) 커널 모듈 및 네트워크 설정
modprobe br_netfilter
cat <<EOF | tee /etc/modules-load.d/k8s.conf
br_netfilter
EOF
sysctl --system
```

---

## STEP 2. containerd 설치 (모든 노드)

kubelet은 CRI(Container Runtime Interface)를 통해 containerd와 통신하여 컨테이너를 실행한다.

```bash
# 2-1) Docker CE Repository 수동 등록
cat << 'EOF' > /etc/yum.repos.d/docker-ce.repo
[docker-ce-stable]
name=Docker CE Stable - $basearch
baseurl=https://download.docker.com/linux/centos/9/x86_64/stable
enabled=1
gpgcheck=0
EOF

# 2-2) containerd 설치
dnf makecache
dnf install -y containerd.io

# 2-3) 기본 설정 파일 생성
mkdir -p /etc/containerd
containerd config default > /etc/containerd/config.toml

# 2-4) 핵심 설정 수정
vi /etc/containerd/config.toml
# - disabled_plugins 에서 "cri" 제거
# - SystemdCgroup = true 로 변경

systemctl restart containerd
systemctl enable containerd
```

---

## STEP 3. kubeadm / kubelet / kubectl 설치 (모든 노드)

```bash
# 3-1) Kubernetes repo 추가
cat <<EOF | tee /etc/yum.repos.d/kubernetes.repo
[kubernetes]
name=Kubernetes
baseurl=https://pkgs.k8s.io/core:/stable:/v1.35/rpm/
enabled=1
gpgcheck=1
gpgkey=https://pkgs.k8s.io/core:/stable:/v1.35/rpm/repodata/repomd.xml.key
EOF

# 3-2) 패키지 설치 및 kubelet 활성화
dnf install -y kubelet kubeadm kubectl
systemctl start kubelet
systemctl enable kubelet
```

| 도구 | 역할 |
|------|------|
| **kubeadm** | 클러스터 초기화/관리 |
| **kubelet** | 각 노드에서 실행되는 에이전트 |
| **kubectl** | 클러스터 조작 명령어 도구 |

---

## STEP 4. 마스터 노드 초기화 (마스터만)

```bash
# 이전 설정 초기화
kubeadm reset -f
rm -rf /etc/cni/net.d
systemctl restart containerd
systemctl restart kubelet

# 클러스터 초기화 (Flannel 사용 시 Pod CIDR 고정)
kubeadm init --pod-network-cidr=10.244.0.0/16
```

---

## STEP 5. kubectl 설정 (마스터만)

```bash
mkdir -p $HOME/.kube
cp /etc/kubernetes/admin.conf $HOME/.kube/config

# 일반 사용자(guest)에도 설정 시
mkdir -p /home/guest/.kube
cp /etc/kubernetes/admin.conf /home/guest/.kube/config
chown -R guest:guest /home/guest/.kube

# 확인
kubectl get nodes
```

---

## STEP 6. CNI (Flannel) 설치 (마스터만)

```bash
kubectl apply -f https://raw.githubusercontent.com/flannel-io/flannel/master/Documentation/kube-flannel.yml

# 설치 후 마스터 노드 Ready 확인
kubectl get nodes
```

---

## STEP 7. 워커 노드 조인

```bash
# 마스터에서 조인 토큰 발급
kubeadm token create --print-join-command

# 각 워커 노드에서 실행
kubeadm join 192.168.10.100:6443 --token <TOKEN> \
  --discovery-token-ca-cert-hash sha256:<HASH>

# 마스터에서 전체 노드 확인
kubectl get nodes
```

---

## kubectl 자동완성 설정

```bash
source <(kubectl completion bash)
echo "source <(kubectl completion bash)" >> ~/.bashrc
```

---

## 관련 페이지

- [K8s-01-Overview.md](K8s-01-Overview.md) — 쿠버네티스 개요
- [K8s-03-Pod-Creation.md](K8s-03-Pod-Creation.md) — kubectl 및 Pod 생성
- [K8s-04-Architecture.md](K8s-04-Architecture.md) — 쿠버네티스 아키텍처
