# TODO
- 해야 할 것을 정리한 페이지입니다.

## 1. 양방향 어레이 대상 공중부양 및 촉각 구현 관련 [Python 코드](https://github.com/AlpacaParker4592/SonicSurface/tree/main/ControlSoftware/Python) 수정
<p align="center">
  <img src="https://github.com/user-attachments/assets/a8d939d8-fb85-4dca-96a4-c5f019827386" width="50%"><br>
  현 Python 코드 실행 시 각 어레이별 focal point 이동축
</p>
<br>

- 현재 Python 코드는 단일 어레이로 작동시키는 데 적합함.
  - 하지만, 양방향 어레이로 작동시킬 때에는 두 어레이 모두 같은 코드로 작동되기 때문에 축 이동 방향이 상반됨(그림 참조).
  - 따라서 X, Y, Z축별 focal point 이동 방향을 각 어레이마다 따로 설정해야 함.
- 다만 Ultraino를 이용한 방법은 정상 작동됨.