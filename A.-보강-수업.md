### A.11.001.쿠버네티스 아이콘
- A.11.001-1.icono-k8s-0.3
- A.11.001-2.icono-k8s-0.31(+0.01 by Hoon)

### A.11.002.쿠버스프레이(kubespray)-v1.22.1


### A.11.003.실습 랩 All-in-one (v1.24.0 - 1)


### A.11.004.API 버전 규칙(alpha, beta, stable)


### A.11.005.기능 게이트(Feature Gates)
- emptyDir를 메모리 형태로 설정
- 쿠버네티스 관리 주체에 따른 차이점
  - RHEL에서는 안정성이 가장 중요하기 때문에,
    - Beta 버전도 사용하지 않고 Stable(GA, General Available)만 포함하는 형태로 배포한다.
  - 관리형 쿠버네티스 혹은 설치형 쿠버네티스
    - Default로는 Beta 기능을 사용할 수 없고 기능을 enable 할 수 있는 옵션을 제공한다.
    - Alpha도 사용할 수 있기는 하나 현업에서는 사용하는 경우가 없다고 보면 된다.
- emptyDir의 신 기능을 개별 쿠버네티스에서 확인
- alpha 기능을 활성화 시키는 방법
  - WorkerNode에서 kubelet 설정 변경 후 재시작
    - vi /etc/sysconfig/kubelet (CentOS 기준)
    - vi /etc/default/kubelet (Ubuntu 기준)
      - KUBELET_EXTRA_ARGS=--feature-gates=SizeMemoryBackedVolumes=true
    - systemctl daemon-reload; systemctl restart kubelet.service

### A.11.006.로드밸런서의 고정(static) IP와 소스 범위(SourceRanges)


### A.11.007.웹UI에서 네트워크 정책 생성하기 (실리움 Cilium 제공) + EKS 메타데이터 조회 막기

### A.11.008.컨피그맵이나 시크릿의 변동을 인식해서 적용하는 리로더(Reloader)


### A.11.009.kubectl을 내가 원하는 곳에서 사용하기


### A.11.010.웹UI 쿠버 대시보드 보다는 렌즈(Lens)


### A.11.011-1.서비스메시 이스티오(Istio) 데모


### A.11.011-2.Online-Boutique와 Sock-Shop 데모


### A.11.011-3.Online-Boutique 데모 on NKS(Naver Kubernetes Service)

### A.11.012.파워유저용 k9s on kui

### A.11.013.이벤트로 애플리케이션의 개수를 자동 조절하기(KEDA)


### A.11.014 각 클라우드(EKS,AKS,GKE,NKS)에서 토폴로지 분배 제약 조건 확인하기(feat. 클라우드 레이블)


### A.11.015.쿠버네티스 v1.24에서 발생할 컨테이너 런타임의 변경에 관해서 (dockershim vs containerd)


### A.11.016.nGrinder를 이용한 HPA 부하 성능 테스트 아키택처


### A.11.017.ReadWriteMany(RWX)를 클라우드에서 잘 사용하는 법


### A.11.018.쿠버네티스 Storage 성능 테스트 도구를 찾는 여정과 kDbench 소개


### A.11.019.가장 가성비 좋게 워커노드를 구성하는 법 (110 pods per node)

### A.11.020.쿠버네티스 실습 랩(v1.22+)을 Vagrant가 아닌 이미지로 바로 구성 설치하는 법


### A.11.021.쿠버네티스 상의 앱 개발 과정을 혁신적으로 줄여주는 텔레프레즌스(telepresense)


### A.11.022.HPA 버전(autoscaling/v2) 업데이트 및 앞으로의 변화


### A.11.023.deprecated 버전을 확인해 주는 pluto와 변경해 주는 kubectl-convert


### A.11.024.컨트롤 플레인과 마스터 노드의 차이

### A.11.025.Pause 컨테이너
