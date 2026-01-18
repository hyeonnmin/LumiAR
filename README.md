# LumiAR
Image-to-3D Reconstruction for AR using 3D Gaussian Splatting

<img src="https://capsule-render.vercel.app/api?type=waving&color=BDBDC8&height=150&section=header" />

## 1. Project Title
LumiAR

> 사용자로부터 입력받은 이미지 또는 영상을 기반으로 3D Gaussian Splatting과 Poisson Surface Reconstruction을 활용해 3D 객체를 복원하고, 이를 AR 환경에서 시각화하는 서비스입니다.

## 2. Project Overview

> 본 프로젝트는 누구나 쉽게 3D 객체를 생성하고 이를 AR 환경에 배치할 수 있도록 지원하는 앱 서비스입니다.

> 사용자는 원하는 물체의 이미지 또는 영상을 입력하며, 입력 데이터는 서버 측 파이프라인을 통해 3D 객체로 복원되어 에셋(asset) 형태로 생성됩니다.

> 생성된 3D 에셋은 클라이언트 앱에서 불러와 AR 환경에 배치하고 시각적으로 확인할 수 있습니다.

> 본 서비스를 통해 사용자는 별도의 3D 모델링 지식 없이도 3D 콘텐츠를 활용할 수 있으며, 전자상거래, 인테리어 등 다양한 상황에서 활용 가능합니다.

## 3. My Role & Contributions

본 프로젝트에서 이미지 기반 3D 복원 기술과 AR 시각화의 연결을 담당하였습니다.

> 이미지/영상 입력으로부터 3D 객체를 생성하는 End-to-End Image-to-3D Reconstruction Pipeline 설계

> 3D Gaussian Splatting 결과를 Poisson Surface Reconstruction으로 변환하여 표면 메쉬 생성

> 불필요한 포인트 제거 및 Noise 감소 처리
> Unity AR Foundation 기반 AR 애플리케이션 개발
> 복원된 3D 에셋을 AR 환경에 배치 및 시각화
> 실제 환경 스케일에 맞춘 오브젝트 정렬 및 인터렉션 구현

## 4. Technical Pipeline





<img src="https://capsule-render.vercel.app/api?type=waving&color=BDBDC8&height=150&section=footer" />
