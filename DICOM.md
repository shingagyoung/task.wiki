### DICOM(Digital Imaging and Communications in Medicine), DCIOM tags

#### - DICOM: 스캐너, 워크스테이션, 서버와 같은 기기 간 의료 영상과 해당 영상의 메타데이터가 저장 및 전송되는 방법을 설명하는 표준.

의료계 영상 저장에 가장 흔하게 사용되는 표준으로, 여러 의료 영상 모달리티\*에서 데이터를 저장하여 진단 연구의 상세한 설명 자료를 만드는 데 사용할 수 있다.
DICOM을 사용하면 영상 볼륨과 환자 데이터를 단일 데이터 저장소에 수집 및 저장할 수 있다.

#### - DICOM tags: 특성을 나타내는 태그이며 16진수이고 (XXXX,XXXX)의 형태로 되어있다. DICOM Group Number와 DICOM Element Number로 분류되기도 한다.

: 나타내는 특성에는 window center, window width, rows, colums, pixel spacing 등이 있다.

<p align="center">
<img src="https://www.radiantviewer.com/dicom-viewer-manual/images/radiant_dicom_viewer_dicom_tags_window.png" width=500 height=300 class=center> </img>
</p>

1. **Coordinate system for medical imaging (LPS, RAS, ..)**:
   의료 분야에서는 이미지 애플리케이션에서 사용되는 세 가지 종류의 coordinate system이 있는데, 각각 world(patient), medical coordinate system이다.

   - World(patient) coordinate system: 모델이 위치해있는 Cartesian coordinate system을 의미한다. 모델 별로 각자의 좌표계가 있지만, 자세와 위치를 나타내기 위해서는 모두 동일한 world coordinate system을 이용한다.

   - Medical coordinate system: Anatomy에 따른 이미지의 coordinate system을 의미한다. 의료용 스캐너는 좌측 상단에서부터 시작하는 배열을 만든다.

<p align="center">
<img src="https://www.slicer.org/w/img_auth.php/thumb/d/de/Image_Coordinats.png/300px-Image_Coordinats.png" width=300 height=300 class=center> </img>
</p>

- 의료 장비마다 각각 3D basis에 대한 정의가 다르나, 대표적으로 LPS나 RAS를 따른다.

  - LPS(Left, Posterior, Superior)는 DICOM 이미지와 ITK toolkit에서 사용된다. LPS는 우측에서 좌측, 전방에서 후방, 하단부에서 상단부로 향하는 방향을 갖는다.

  - RAS(Right, Anterior, Superior)는 NIfTI, 3D Slicer에서 사용되며 좌측에서 우측, 후방에서 전방, 하단부에서 상단부로 향하는 방향을 갖는다.

<p align="center">

|                                                                                     DICOM                                                                                      |                                                                                     NIfTI                                                                                      |
| :----------------------------------------------------------------------------------------------------------------------------------------------------------------------------: | :----------------------------------------------------------------------------------------------------------------------------------------------------------------------------: |
| <ul><li>x-axis values increase from right to left</li><li>y-axis values increase from anterior to posterior</li><li>z-axis values increase from inferior to superior</li></ul> | <ul><li>x-axis values increase from left to right</li><li>y-axis values increase from posterior to anterior</li><li>z-axis values increase from inferior to superior</li></ul> |
|                                                ![LPS](https://kr.mathworks.com/help/medical-imaging/ug/dicom_axes_withfeet.png)                                                |                                                ![RAS](https://kr.mathworks.com/help/medical-imaging/ug/nifti_axes_withfeet.png)                                                |

</p>

1.  **Pixel spacing(0028,0030), Slice thickness(0018,0050)**

- Pixel spacing: Pixel spacing은 이차원 상 픽셀의 중앙지점 간의 거리를 의미한다. Spacing은 방향에 따라서 column과 row로 구분된다.

<p align="center">
<img src="https://insightsoftwareconsortium.github.io/SimpleITK-Notebooks/Python_html/ImageOriginAndSpacing.png" width=500 height=400 class=center> </img>
</p>

- Slice thickness: Slice thickness는 스캔 과정에서 얻게 된 개별 이미지 슬라이스의 thickness를 의미한다. 이미지 슬라이스의 top과 bottom 간의 거리나 section의 depth를 지칭한다. 일반적으로 mm 단위로 표시한다.

<p align="center">
<img src="https://media.springernature.com/lw685/springer-static/image/art%3A10.1007%2Fs10140-020-01864-4/MediaObjects/10140_2020_1864_Fig2_HTML.png" width=500 height=350 class=center> </img>
</p>

3. **Image Orientation (Patient) (0020,0037)**
   환자의 방향이 Axial, Sagittal, Coronal 어떤 방향인지 나타낸다. DICOM 볼륨들을 한꺼번에 읽어와서 DICOM Header로 방향을 알 수 있다. 첫번째 행과 첫번째 열의 방향 코사인 값이다.

<p align="center">
<img src="https://i.stack.imgur.com/uuWHD.png" width=500 height=350 class=center> </img>
</p>

<p align="center">
<img src="https://dicom.nema.org/medical/dicom/2015b/output/chtml/part17/figures/PS3.17_TTT.2.7-4.svg" width=500 height=350 class=center> </img>
</p>

4. **Patient Position(0020,0032)**
   이미지 촬영 기기의 공간에서의 환자의 자세를 나타낸다.

<p align="center">
<img src="https://dicom.nema.org/medical/dicom/current/output/html/figures/PS3.3_C.7.3.1.1.2-1.svg" width=500 height=350 class=center> </img>
</p>

\*모달리티: 이미지, 영상 획득 장비. CT, PET, MRI, X선, 초음파와 같은 방사선 영상 모달리티 포함.

---

#### Reference

- https://kr.mathworks.com/discovery/dicom.html
- https://www.slicer.org/wiki/Coordinate_systems#Image_coordinate_system
- https://tistory.hu-nie.com/entry/DICOM%EC%9D%98-%EB%AA%A8%EB%93%A0-%EA%B2%83-1
- https://4263.tistory.com/entry/%EB%AA%A8%EB%8B%AC%EB%A6%AC%ED%8B%B0Modality
- https://hippo0718.tistory.com/3
- https://dicom.innolitics.com/ciods/ct-image/general-series/00185100
- https://kr.mathworks.com/help/medical-imaging/ug/medical-image-coordinate-systems.html
- 좌표계: https://darkpgmr.tistory.com/77
