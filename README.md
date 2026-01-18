<img src="https://capsule-render.vercel.app/api?type=waving&color=BDBDC8&height=150&section=header" />

## 1. Project Title
> ## LumiAR

> 사용자로부터 입력받은 이미지 또는 영상을 기반으로 3D Gaussian Splatting과 Poisson Surface Reconstruction을 활용해 3D 객체를 복원하고, 이를 AR 환경에서 시각화하는 서비스입니다.

---

## 2. Project Overview

> ### 본 프로젝트는 누구나 쉽게 3D 객체를 생성하고 이를 AR 환경에 배치할 수 있도록 지원하는 앱 서비스입니다.
> 
> 사용자는 원하는 물체의 이미지 또는 영상을 입력하며, 입력 데이터는 서버 측 파이프라인을 통해 3D 객체로 복원되어 에셋(asset) 형태로 생성됩니다.
> 
> 생성된 3D 에셋은 클라이언트 앱에서 불러와 AR 환경에 배치하고 시각적으로 확인할 수 있습니다.
> 
> 본 서비스를 통해 사용자는 별도의 3D 모델링 지식 없이도 3D 콘텐츠를 활용할 수 있으며, 전자상거래, 인테리어 등 다양한 상황에서 활용 가능합니다.

---

## 3. My Role & Contributions

> ### 본 프로젝트에서 이미지 기반 3D 복원 기술과 AR Rendering 및 연결을 담당하였습니다.
>
> - 이미지/영상 입력으로부터 3D 객체를 생성하는 End-to-End Image-to-3D Reconstruction Pipeline 설계
>
> - 3D Gaussian Splatting 결과를 Poisson Surface Reconstruction으로 변환하여 표면 메쉬 생성
>
> - 불필요한 포인트 제거 및 Noise 감소 처리
> 
> - Unity AR Foundation 기반 AR 애플리케이션 개발
> 
> - 복원된 3D 에셋을 AR 환경에 배치 및 시각화
> 
> - 실제 환경 스케일에 맞춘 오브젝트 정렬 및 인터렉션 구현

---

## 4. Technical Pipeline

<img width="5490" height="801" alt="Untitled diagram-2026-01-08-120806" src="https://github.com/user-attachments/assets/32eeaae2-e4e8-4dd4-b621-9e8b38db03ce" />

> ### Input
> 
> User Images / Videos
> 
> - 사용자가 복원하고자 하는 물체의 이미지 또는 영상을 입력으로 제공한다.
> 
> <details> <summary><b>Input Example</b></summary>
> <img width="500" alt="Untitled diagram-2026-01-08-120806" src="https://github.com/user-attachments/assets/a22a4cca-95fe-4810-b661-72d0cd478c2a" />
> </details>

---

> ### Segmentation
> 
> Object Segmentation (SAM2)
> 
> - 배경을 제거하고 물체 영역만 추출하여 물체만 3D 복원한다.
> 
> <details> <summary><b>Segmentation Result</b></summary>
> <img width="500" alt="Untitled diagram-2026-01-08-120806" src="https://github.com/user-attachments/assets/93bec755-5051-420f-b54c-84626682b7fb" />
> </details>

---

> ### SfM
>
> Structure-from-Motion (COLMAP)
> 
> - 다중 시전 이미지로부터 카메라 포즈와 sparse point cloud를 추정한다.
>
> <details> <summary><b>SfM Output</b></summary>
> <img width="500" alt="Untitled diagram-2026-01-08-120806" src="https://github.com/user-attachments/assets/69d6b523-d0bc-4a1b-9097-b50b6da03b53" />
> </details>

---

> ### 3DGS
>
> 3D Gaussian Splatting Training
> 
> - SfM 결과를 기반으로 point-based 표현을 학습하여 외형 정보를 복원한다.
>
> <details> <summary><b>3DGS Rednering Result</b></summary>
> <img width="500" alt="Untitled diagram-2026-01-08-120806" src="https://github.com/user-attachments/assets/cc32dc67-3c2d-42d0-937c-4cdabb4b8ff1" />
> </details>

---

> ### Noise Removal
>
> kNN-based Outlier Filtering
> 
> - 학습 결과에 포함된 노이즈 포인트를 제거한다.
>
> <details> <summary><b>Noise Remove Result</b></summary>
> <img width="500" alt="Untitled diagram-2026-01-08-120806" src="https://github.com/user-attachments/assets/e315f882-4a39-467d-9af3-74a9c6e83c06" />
> </details>

---

> ### Surface Reconstruction
>
> Poisson Surface Reconstruction
> 
> - 필터링된 포인트를 기반으로 연속적인 surface mesh를 복원한다.
>
> <details> <summary><b>Surface Reconstruction Result</b></summary>
> <img width="500" alt="Untitled diagram-2026-01-08-120806" src="https://github.com/user-attachments/assets/f95a7757-f278-4139-8aa5-d535720e35f5" />
> </details>

---

> ### AR Visulization
>
> AR Visualization
> 
> - Surface Mesh를 이용해 geometry 및 occlusion을 처리한다.
> - 3D Gaussian Splatting을 활용해 물체 외형을 표현한다.
>
> <details> <summary><b>AR Result</b></summary>
> <img width="500" alt="Untitled diagram-2026-01-08-120806" src="https://github.com/user-attachments/assets/63c37f43-5231-4960-93c4-e342e9d221b8" />
> </details>

---

## 5. Key Techniques & Challenges

> ### 5.1 Background Noise Problem in 3D Gaussian Splatting
>
> ### Problem
> 
> 물체만 Segmentation(SAM2)된 이미지를 사용해 3D Gaussian Splatting을 학습하면, 배경이 검정색으로 처리됩니다.
> 
> 하지만 SfM 및 3DGS 학습 과정에서 배경 영역에 noise point가 남게 되면, 해당 point가 검정색 Gaussian으로 학습되어 최종 결과에 남게된다.
>
> 이로 인해:
>  - 물체 주변에 검정색 점들이 떠다니는 현상 발생
>  - AR 환경에서 시각적 품질 저하 및 몰입도 감소
>
> ### Solution
>
> kNN 기반 Outlier Filtering을 적용하여 배경 노이즈 포인트를 제거
> 
> - 3DGS 학습 결과 Point Cloud에 대해 k-Nearest Neighbor 거리 분포 분석
> - 주변 이웃과 거리가 큰 포인트를 Outlier로 판단하여 제거
> - 배경에 해당하는 희박한 Gaussian 제거 → 물체 표면만 유지
>
> ### Result
>
> - 배경 노이즈 제거로 3DGS 렌더링 품질 향상
> - AR 환경에서 깨끗한 실루엣 확보 

---

> ### 5.2 Geometry Absence Problem for AR Interaction
>
> ### Problem
> 
> 3D Gaussian Splatting은 Point-based Rendering 방식이기 때문에 실제 기하 정보(Geometry)가 존재하지 않습니다.
> 
> 하지만 AR 환경에서는:
>  - Plane 충돌 처리
>  - 물체 충돌 처리 
>
> 등을 위해 Mesh 기반 Geometry가 필수입니다.
> 
> ### Solution
>
> Poisson Surface Reconstruction을 통해 Point Cloud를 Mesh로 변환하여 문제 해결
> 
> - 3DGS → kNN Filtering → Poisson Surface Reconstruction
> - Mesh는 Physics / Occlusion / Interaction 전용 Geometry로 사용
> - 3D Gaussian Splatting은 시각적 외형 렌더링(Rendering) 전용으로 사용
>
> 즉, 하나의 객체를 다음과 같이 분리하여 사용했습니다:
>
> | 역할 | 사용 데이터 |
> |-----------|-----------|
> | Visual Rendering | 3D Gaussian Splatting |
> | Interaction / Physics / Occlusion | Poisson Surface Mesh |
> 
> ### Result
>
> - 실제 AR 환경에서 충돌 및 상호작용 가능

---

> ### 5.3 Android Device Compatibility Issue in Unity 3DGS Renderer
>
> ### Problem
> 
> Unity용 3D Gaussian Splatting 오픈소스 렌더러를 사용했지만:
> 
>  - PC 환경에서는 정상 동작
>  - Android 기기에서는 시간이 지날수록 Gaussian이 점점 사라지는 현상 발생 
>
> 디버깅 결과, Radix Sort 기반 Gaussian 정렬 과정에서 Android 메모리 환경에 맞지 않는 버퍼 크기 및 메모리 사용 방식이 원인이었습니다.
> 
> ### Solution
> 
> - Android 환경에 맞게 Structured Buffer 메모리 사용량 최적화
> - Radix Sort 단계에서 사용하는 버퍼 크기 및 정렬 파이프라인 수정
> 
> ### Result
>
> - Android 기기에서도 안정적인 3DGS 렌더링 달성
> - 장시간 실행 시에도 Gaussian 소실 현상 제거

---

## 6. System Architecture

---

## 7. Demo & Results

> https://youtu.be/epArdaDE6Kc

---

## 8. Tech Stack & Tools

> ### Core Technologies
> - 3D Gaussian Splatting – Image-based 3D reconstruction
> - Poisson Surface Reconstruction – Surface mesh generation
> - Structure-from-Motion (COLMAP) – Camera pose estimation & sparse geometry
> - SAM2 – Object segmentation

> ### Programming & Frameworks
> - Python – Reconstruction pipeline, Poisson meshing, kNN-based noise removal
> - Unity – AR application development
> - Unity AR Foundation – AR rendering & interaction

> ### Rendering
> - Unity URP (Vulkan / DirectX12) – Mobile AR rendering pipeline

> ### Tools & Libraries
> - Open3D – Point cloud processing
> - COLMAP – SfM reconstruction
> - PyTorch – 3DGS training
> - ffmpeg – Video frame extraction

<img src="https://capsule-render.vercel.app/api?type=waving&color=BDBDC8&height=150&section=footer" />
