# Home
SonicSurface 관련 위키입니다.

# Abilities
## 1. 입자 공중부양(Particle Levitation)
<p align="center">
  <img src="https://github.com/user-attachments/assets/39a10892-7c28-4502-96eb-c5c6ad4d1eeb" width="70%">
</p>

- Ultraino 소프트웨어 또는 Python 코드를 통해 공중부양을 구현할 수 있습니다.
- 아래의 제작 방법을 참고하길 바랍니다.

## 2. 공중 촉각 구현(Acoustic Haptic Sensation)
<p align="center">
  <img src="https://github.com/user-attachments/assets/e51a9abf-edb5-438b-a34b-bc5e354d25fc" width="70%">
</p>

- FPGA(PCB 기판의 마더보드, 즉 중앙에 장착된 작은 기판)에 [기존의 Levitation 파일](https://github.com/AlpacaParker4592/SonicSurface/blob/main/Firmware/FPGAPrimaryNoCalib.jic) 업데이트 대신 [Tactile Modulation 파일](https://github.com/AlpacaParker4592/SonicSurface/blob/main/Firmware/FPGATactileModulation.jic)을 업데이트하거나, 기존 파일을 업데이트하되 [Python 코드](https://github.com/AlpacaParker4592/SonicSurface/blob/main/ControlSoftware/Python/TestBeamStearingWithAudibleMod.py)를 실행함으로써 공중에서 촉각을 구현할 수 있습니다.
<br><br>
<p align="center">
  <img src="https://github.com/user-attachments/assets/ab2e48d6-b2b6-415a-8d2b-047a9031ff36" width="70%"><br>
  초음파 변조 과정(출처: Sierra Circuits <a href="https://www.protoexpress.com/blog/microwave-pcb-material-selection-and-cpw-for-signal-integrity/">링크 참조</a>)
</p>

- 이는 초음파 변조(Ultrasound Modulation)에 기반한 기술로, [피부로 초음파 감지가 가능한 범위인 60~400Hz의 음파](https://www.jneurosci.org/content/15/4/2808)를 발생시킬 수 있도록 했습니다.
  - 이를 위해 트랜스듀서별로 40kHz(=4만Hz)의 초음파를 실시간으로 볼륨을 바꿔가며 발생시키는 방법을 사용했습니다.

## 3. 편방향 스피커(Parametric Speaker)

- 스피커가 향하는 방향 외에는 소리가 들리지 않도록 하는 기능입니다([YouTube 검색 결과 참조](https://www.youtube.com/results?search_query=Parametric+Speaker)).
- [공중 촉각을 구현할 때 사용한 코드](https://github.com/AlpacaParker4592/SonicSurface/blob/main/ControlSoftware/Python/TestBeamStearingWithAudibleMod.py)와 동일한 코드를 사용함으로써 편방향 스피커를 구현 가능합니다.
  - 공중 촉각 구현과 동일하게 초음파 변조 기술을 응용하여 구현되었습니다.

# 필요한 재료
[사이드바의 "필요한 재료, 최소 개수 및 예시 링크"](https://github.com/AlpacaParker4592/SonicSurface/wiki/%ED%95%84%EC%9A%94%ED%95%9C-%EC%9E%AC%EB%A3%8C,-%EC%B5%9C%EC%86%8C-%EA%B0%9C%EC%88%98-%EB%B0%8F-%EC%98%88%EC%8B%9C-%EB%A7%81%ED%81%AC) 문서를 참조하시길 바랍니다.

# How to Make
[사이드바의 "어레이 제작 방법"](https://github.com/AlpacaParker4592/SonicSurface/wiki/%EC%96%B4%EB%A0%88%EC%9D%B4-%EC%A0%9C%EC%9E%91-%EB%B0%A9%EB%B2%95-(How-to-Make-a-Transducer-Array))을 참조하시길 바랍니다.