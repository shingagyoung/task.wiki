### NRRD(Nearly raw raster data)
#### n차원의 Raster data의 표현 및 처리를 위한 파일 형식.


```
NRRD0001
type: unsigned char
dimension: 2
sizes: 128 128
encoding: raw

WYXWYWVUVUSSTSPOPOOL...(data)
```
[NRRD header 예시]

항상 `NRRD`로 파일이 시작하기 때문에 해당 파일이 nrrd 임을 알 수가 있다. "NRRD000X"에서 `X`는 파일 포맷의 버전을 의미한다. 

헤더와 데이터가 동일한 파일에 있는 "attached header" 형식과 헤더와 데이터가 두 개의 서로 다른 파일에 있는 "detached header" 두 종류로 나뉜다. NRRD 파일은 ".nrrd"로 끝나고, 만일 detached header 형식인 경우는 ".nhdr"로 끝난다. PNG, JPG, DICOM 형식과는 다르게 텍스트 에디터로도 데이터를 읽을 수 있다. 

헤더에서는 해당 데이터가 몇 차원인지, 사이즈는 몇 인지, 타입은 무엇인지 등 데이터를 다루는 데 필요한 정보들을 제공한다. 주어진 정보를 이용하여 데이터를 읽을 수 있다.

*Raster data: 규칙적인 픽셀 크기를 가진 격자형 데이터. 격자의 이미지를 집합으로 모아서 형상을 시각화한다.

<p align="center">
<img src="https://docs.qgis.org/2.18/ko/_images/raster_dataset.png" width=200 height=200> </img>
</p>

---
#### Reference
- https://teem.sourceforge.net/nrrd/
- https://pynrrd.readthedocs.io/en/stable/background/about.html
- https://docs.qgis.org/2.18/ko/docs/gentle_gis_introduction/raster_data.html
- https://brunch.co.kr/@gis/17
  