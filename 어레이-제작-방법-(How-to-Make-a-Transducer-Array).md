#  Prologue. 제작하기 전에
- 메인 페이지에서 소개한 구성품 외에 인두기, 리플로우 오븐 등 여러 도구를 사용해야 합니다.
  - 제작 절차마다 별도로 필요한 도구를 작성했습니다.
- 구성품은 [별도 페이지(작성 예정)]()에서 구매 가능합니다.
  - 위 페이지에서 소개한 사이트는 실제로 구매하기 위해 접속한 사이트로, 다른 사이트에서도 구매 가능합니다.
- 제작 과정은 UPNA Lab에서 업로드한 [instructables 페이지](https://www.instructables.com/SonicSurface-Phased-array-for-Levitation-Mid-air-T/)을 기반으로 작성되었으며, 이미지 또한 해당 사이트의 것을 인용했습니다. 필요한 경우 동일 연구실에서 업로드한 [YouTube 영상](https://youtu.be/vAEZvYlUnEM)을 참고할 수 있습니다.
  - (구성품 외) 제작 과정별로 필요한 도구와 팁은 개인적으로 어레이를 제작한 경험을 더하여 작성되었습니다.
---
# 제작 과정 
## 1. PCB 보드에 솔더 스프레드 펼치기
### 1-1. 필요한 도구
- 솔더 스프레드(a.k.a. 크림납) 및 주사기 손잡이
- 솔더 스프레드 도포용 스패츌러(a.k.a. 헤라)
  - 금속 또는 플라스틱 스패츌러 추천. 주방용 고무 스패츌러는 추천하지 않음.
- 이소프로필 알코올 및 주사기
  - 먼지 제거용. 약국 또는 온라인에서 주문 가능.
  - 매뉴얼에는 쓰여져 있지 않았지만, 어레이 제작 시 99% 농도를 사용했었음.
- 먼지 제거용 천(흔히 총기 손질할 때 쓰는 천)

### 1-2. 절차
![Stencil.png](https://github.com/user-attachments/assets/1843dfa8-881b-4020-9e1f-5abd4b296227)

1. 이소프로필 알코올과 천으로 스텐실의 먼지를 제거하세요.
2. 솔더 스프레드를 펼칠 보드 양 옆에 여분의 보드를 테이핑하세요.
3. 보드 위에 스텐실을 올려서 납땜할 공간과 맞춘 뒤, 스프레드를 도포하세요.
    - 스텐실도 별도로 테이핑하는 것을 추천드립니다.
4. 스프레드 도포 후 스텐실을 제거해주세요.
    - 추후 재사용할 경우 스텐실에 묻은 잔여물을 제거하길 바랍니다.

### TIP. 스프레드 도포 관련
- 스텐실은 중간에 휘는 부분이 없도록 최대한 평평하게 고정해야 합니다.
  - 도포 시 패드에 스프레드가 과잉 도포되어 납땜이 제대로 이뤄지지 않을 수 있습니다.

## 2. PCB 보드에 SMD 부품 납땜하기

### 2-1. 필요한 도구
- SMD 부품 등 초소형 부품용 족집게
  - 다이소 등에서 구매 가능
- 리플로우 오븐
  - 해당 페이지 작성자는 [다음 사이트](https://www.coupang.com/vp/products/8520377756)와 같은 종류의 제품을 사용함.
  - 알리 익스프레스 등에서도 구매 가능
- 멀티미터
- 납땜용 열풍기
  - 부분적으로 납이 녹지 않았을 때 마저 녹이는 용도
- 솔더윅
  - 필요 이상으로 녹인 납을 제거하는 용도

### 2-2. 절차

![FERWCLHKQSKACPZ](https://github.com/user-attachments/assets/e20e10ac-27a9-4e4f-af35-7fa787516e9d)|![Placing.png](https://github.com/user-attachments/assets/e676554e-d8f9-4f7e-9fd4-345c51cd52e5)|
---|---|

1. 드라이버(발 개수 4x2개)를 PCB판에 올려놓으세요.
    - 드라이버의 방향(구석의 홈이 파진 부분)은 **PCB판에 표기된 방향과 일치**해야 합니다.
2. 시프트 레지스터(발 개수 8x2개)를 PCB판에 올려놓으세요.
    - 마찬가지로 드라이버의 방향(구석의 홈이 파진 부분)은 **PCB판에 표기된 방향과 일치**해야 합니다.
3. 세라믹 캐퍼시터(양 옆이 금속 재질인 조그만 부품. instructables 사이트 참조)를 올려놓으세요.
    - 해당 부품은 극성에 상관없이 놓아도 됩니다.
4. 위 세 부품을 올려놓았으면 조심스럽게 리플로우 오븐에 투입한 후 가열하세요.
    - 오븐을 처음 사용하시는 분들은 유튜브 영상 등을 참고하길 바랍니다. [예시 링크](https://youtu.be/cOWNIbI-wgU?si=L5c-tgHVvmKnVN4B)
5. 땜납이 충분히 녹을 정도로 가열한 이후, 멀티미터로 세라믹 캐퍼시터의 양 옆(정확히는 캐퍼시터가 위치한 금속 패드) 192군데에서 쇼트가 일어나는지 확인하세요.
    - 쇼트가 일어나면 열풍기 등을 사용하여 스프레드를 마저 녹이거나 부품을 재납땜해야 합니다.

### TIP. 리플로우 오븐 관련
- 가능하다면 오븐에 투입하기 전 부품의 접지면이 패드와 최대한 닿도록 위치시켜야 합니다.
- 사용하는 오븐에 따라 부분적으로 땜납이 녹지 않을 수 있습니다. 이 경우 열풍기를 사용하여 마저 녹이거나 기판을 돌려가면서 다시 구워야 합니다.

## 3. Through-hole 부품 납땜하기
### 3-1. 필요한 도구
- 인두기 및 실납
- 솔더윅

### 3-2. 절차
![FZH1U2OKQUX6S1M](https://github.com/user-attachments/assets/3ca89acb-617f-4c61-8eb0-b248e49e19df)

1. FPGA 헤더 커넥터(2x22), 파워 레일 커넥터(2x2), 포트 커넥터(3x2), DC 배럴을 배치하고 인두기로 납땜하세요.

## 4. FPGA에 프로그램 설치 후 채널 확인하기
### 4-1. 필요한 도구
- 오실로스코프, 프로브
  - 오실로스코프는 추후 캘리브레이션 과정을 위해 2채널 이상의 제품을 사용할 것.
  - 프로브는 2개 구매 필요(현 과정에서는 1개 필요. 2개는 추후 캘리브레이션 과정에서 사용됨.)
- 파워 서플라이
  - [예시 제품 링크](https://icbanq.com/P002319448)
  - 2채널의 제품을 사용할 것(5V 및 9V의 전원 공급 목적).
- USB Blaster
  - 왠만하면 [해당 링크](https://www.eleparts.co.kr/goods/view?no=436428)의 상품처럼 정품을 사용하는 것이 좋음.
  - 기타 가품도 값싼 가격(3~4천원대)에 판매하고 있으나, 사용했을 때 정품보다 프로그램 업데이트 속도가 현저히 느린 것을 확인함.
- FPGA(CoreEP4CE6)와 호환되는 프로그램(Quartus II Programmer)
  - [해당 사이트](https://www.intel.co.kr/content/www/kr/ko/software-kit/849770/intel-quartus-prime-lite-edition-design-software-version-24-1-for-windows.html)에서 다운로드 및 설치 가능함.
  - 해당 페이지 작성자가 사용한 버전: [13.1](https://www.intel.co.kr/content/www/kr/ko/software-kit/666221/intel-quartus-ii-web-edition-design-software-version-13-1-for-windows.html)
  - 유의사항: 추후 캘리브레이션 과정에서 Programmer 외 다른 프로그램도 사용해야 하므로 Multiple Download를 할 것.
- [SonicSurface 레포지토리](https://github.com/AlpacaParker4592/SonicSurface) 내 FPGAPrimaryNoCalib.jic 파일
  - [해당 링크](https://github.com/AlpacaParker4592/SonicSurface/blob/main/Firmware/FPGAPrimaryNoCalib.jic)에서 내려받을 수 있음(단, 추후 제작을 위해 레포지토리를 통채로 내려받는 것을 추천함.).

### 4-2. 절차([YouTube 영상](https://youtu.be/vAEZvYlUnEM?si=6aNibWrCSc8lPdN8&t=229)을 참고하면서 진행하는 것을 권장함)
![F6J4FD6KQUX6S5J](https://github.com/user-attachments/assets/99bae63b-c135-4d90-9184-9b8bcfba5368)|![F60R2PKKQUX6S5M](https://github.com/user-attachments/assets/471ccbfd-3cfb-4f2f-b745-b4455355d338)|![FZKYT30KQUX6S51](https://github.com/user-attachments/assets/7494e8ac-4e57-4d8b-b58f-f36b47081220)|
---|---|---|

1. (FPGA에 동봉된) 파워 케이블과 JIC 케이블을 FPGA와 컴퓨터에 연결하세요.
2. Quartus II Programmer를 실행한 후 FPGA가 연결되는지 확인하세요.
3. Github 레포지토리에서 제공하는 `primaryNoCalib.jic` 파일을 선택한 후 Start 버튼을 클릭하여 FPGA에 프로그램을 업데이트하세요.
    - 해당 파일은 제1보드, 즉, top 보드로 활용됩니다. Secondary JIC 파일은 bottom 보드로 사용됩니다.
4. 업데이트 이후 FPGA를 껐다가 다시 켜서 L4 부분의 LED가 깜박거리는지 확인하세요.
    - 그 이외 LED(L1 - L3)의 점등 여부는 신경쓰지 않아도 됩니다.
5. FPGA를 PCB판에 설치한 후, 5볼트 레일에는 5V를, 18볼트 레일에는 9V를 공급하세요(이미지 참고).
6. 오실로스코프에 프로브를 연결한 후 프로브에 있는 핀 2개로 트랜스듀서가 위치할 금속 패드를 접촉시켜서, 해당 부분 256군데 모두에서 4만 헤르츠(Hz), 9V peak-to-peak(Vpp)를 발생되는지 체크하세요.
    - 발생하지 않는다면 해당 부분의 드라이버나 시프트 레지스터가 잘못 배치되었거나 부품 자체의 문제일 수 있습니다. 부품을 교체하거나 열풍기로 재납땜하여 재배치해야 합니다.

### Tip. Quartus II Programmer에서의 프로그램 업데이트 관련
- Programmer에서 FPGA를 인식하지 못하는 경우가 있습니다.
  - JTAG나 전원 케이블이 제대로 연결되었는지 확인하고, 그럼에도 문제가 발생할 경우 FPGA가 고장났을 가능성이 큽니다.

### Tip. USB Blaster 관련
- 정품 여부와 상관없이 인식이 되지 않는 문제가 발생할 수 있습니다.
  - 이는 USB 드라이버를 수동으로 설치해야 해결 가능한 문제이므로, [해당 링크](https://velog.io/@webserver3315/Cyclone-IV-FPGA-Quartus-%EC%84%A4%EC%B9%98-%EB%B0%8F-USB-Blaster-%EB%93%9C%EB%9D%BC%EC%9D%B4%EB%B2%84-%EC%84%A4%EC%B9%98)를 참고하여 문제를 해결할 수 있습니다.
  - 위 링크를 통해 문제가 해결되지 않는 경우, 별도로 구글링하여 문제를 해결해야 합니다.

## 5. 트랜스듀서 상태 확인 후 PCB 보드에 납땜하기
### 5-1. 필요한 도구
- 3D 프린터 또는 레이저 커팅기
- 오실로스코프, 프로브
- 파워 서플라이
- 인두기 및 실납
- 솔더윅

### 5-2. 절차
![FU5DNWEKQUX6SAU](https://github.com/user-attachments/assets/94dad02b-eb98-49b2-bff9-cd814a53de26)|![FIQ01YYKQUX6SAZ](https://github.com/user-attachments/assets/c3878056-4479-4c1c-b35d-e211fe5b7198)|
---|---|

1. 3D 프린터나 레이저 커팅기로 [레포지토리 내에 포함된 스페이서](https://github.com/AlpacaParker4592/SonicSurface/tree/main/Mech/spacer)를 준비하세요.
    - 트랜스듀서의 높이를 균일하게 하는 데 필요합니다.
2. 트랜스듀서를 납땜하세요. 납땜 전 접착제로 스페이서를 기판에 붙여도 됩니다.
3. 트랜스듀서 납땜 후, 기판에 5볼트와 9볼트 전원을 연결하세요. 이후, 오실로스코프로 트랜스듀서 256개 모두 초음파가 발생하는지 확인하세요.

### TIP. 트랜스듀서 납땜 관련
- 원문 매뉴얼에는 납땜 전 트랜스듀서의 극성을 확인하라는 절차가 있습니다. 다만 극성을 확인하지 않아도 제작하는 데 지장은 없습니다.
- 트랜스듀서를 한 번에 납땜한 후 확인하는 것 보다는 부분적으로 납땜 후 초음파 발생 여부를 확인하는 것이 좋습니다.
  - 트랜스듀서 자체에서 고장이 나는 경우가 있어, 트랜스듀서를 탈착하기 조금이나마 쉬워집니다.
  - 트랜스듀서 이외에 드라이버 혹은 시프트 레지스터에서 문제가 발생하는 경우가 종종 있습니다. 이 경우, 열풍기 등으로 재납땜하길 바랍니다.

### TIP. 전류 수치 확인 관련
- 원문 매뉴얼에서는 트랜스듀서 납땜 이후 전원 연결 시 5V와 9V 레일에 각각 0.1A와 0.9A의 전류가 흐르는지 확인하라는 문구가 있습니다. 해당 수치만큼의 전류가 나오지 않더라도 (0.001A 등이 아닌) 유의미한 값이 나오면 다음 과정으로 넘어가도 됩니다. 

## 6. 캘리브레이션(트랜스듀서별 phase delay 조정하기)
### 6-1. 필요한 도구
- [Apache NetBeans](https://netbeans.apache.org/front/main/index.html) 소프트웨어
  - Ultraino 소프트웨어 구동용 프로그램
- [Ultraino](https://github.com/asiermarzo/Ultraino) 소프트웨어
  - 실행 전 [JDK 11](https://www.oracle.com/java/technologies/downloads/#java11)을 설치할 것
- 오실로스코프, 프로브 2개
- 파워 서플라이

### 6-2. 절차(절차 3개 모두 [YouTube 영상](https://youtu.be/vAEZvYlUnEM?si=MZOXNF9sZjt9mMDg&t=364)을 참고하면서 진행하는 것을 권장함)
#### 6-2-1. 절차 1: 캘리브레이션 전 소프트웨어 세팅하기
![FQHPICYKQUX6SJR](https://github.com/user-attachments/assets/ac9ece49-49e9-4d5f-b264-0b44fc73322d)|![F866CPZKQUX6SJT](https://github.com/user-attachments/assets/00c18559-6164-4817-b940-5b1395c4f443)|
---|---|

1. 아두이노 나노를 이용하여 기판 컴퓨터와 연결하세요. 동시에 파워 서플라이(9V)와도 연결되어 있어야 합니다.
    - 이미 아두이노로 연결된 상태이므로 5V 파워 레일은 연결하지 않아도 됩니다.
2. Ultraino 소프트웨어 실행 후 레포지토리 내 [`emptyboard.xml.gz`](https://github.com/AlpacaParker4592/SonicSurface/blob/main/Simulations/emptyboard.xml.gz) 파일을 로드하세요.
    - 압축을 풀지 말고 로드하세요.
3. 파일 로드 후, `devices` 탭에서 `chainnedFPGA`를 선택하세요. 그 다음 `Connect` 버튼을 클릭하여 연결하세요.
4. `Trans` 탭을 클릭한 다음 `Select All` 버튼을 누르거나 단축키 `A`를 클릭하여 트랜스듀서를 모두 선택하세요. 이후 `W` 버튼을 눌러 트랜스듀서를 켜세요.
    - 이때 파워 서플라이(9V)에 표시된 전류 수치가 변화하면 다음 단계로 진행하길 바랍니다.

#### 6-2-2. 절차 2: 트랜스듀서별로 캘리브레이팅하기
![](https://github.com/user-attachments/assets/5544c9b2-7e1b-43d2-83a6-c49270c1103a)|![](https://github.com/user-attachments/assets/a3583055-2361-443b-8eb1-d2be3f874c37)|
---|---|
![](https://github.com/user-attachments/assets/201f42ae-01f6-4161-8516-6b48b5b43b19)|![](https://github.com/user-attachments/assets/fc2f9b90-707a-48ae-946d-3335eeb032e2)|

1. 오실로스코프 중 한 채널은 D 포트와 GND(그라운드)에 연결하여 참조 신호(reference signal, 그림에서는 사각형 하늘색 파동)가 나오는지 확인하세요. 다른 채널은 여분의 트랜스듀서에 연결하세요.
2. Ultraino 소프트웨어에서 첫 트랜스듀서를 켠 다음, 오실로스코프에 연결된 트랜스듀서를 그 위에 올려놓아 사인파(그림에서는 노란색 파동)가 나오는지 확인하세요.
    - 파동이 확인되지 않으면 트랜스듀서 또는 드라이버, 시프트 레지스터에 문제가 있을 수 있습니다. 부품 교체, 재납땜 등으로 해결하길 바랍니다.
3. 이후 `H`(앞으로 이동), `J`(뒤로 이동), `K`(180도 변경) 키를 눌러 phase delay를 조정합니다.
4. 같은 방법으로 256개 모두 phase delay를 조정합니다.
    - `M` 키를 눌러 다음 트랜스듀서로 이동할 수 있습니다.

#### 6-2-Extra. 절차 3: 조정한 파일에서 추출한 데이터로 FPGA 업데이트하기
- 해당 과정은 건너뛰어도 되지만, 페이지 저자의 의견으로는 진행하는 것을 **강력히 권장**합니다.
  - NetBeans 프로그램을 사용하면서 실수로라도 특정 키를 클릭하면 조정한 배열이 초기화되는 문제가 발생합니다. 따라서 트랜스듀서 조정 후 펌웨어에 업데이트하는 것이 가장 좋습니다.

![](https://github.com/user-attachments/assets/2ce3289d-3339-45f8-95f0-10eaf6055a2c)|![](https://github.com/user-attachments/assets/0078acb4-d38f-4f59-9daf-a48ba340e5d9)|
---|---|

1. 트랜스듀서를 모두 조정했다면, 상단의 `Transducers` > `Assignment`를 클릭하여 설정창을 여세요.
2. `phase` 부분에서 `Set` 버튼을 클릭한 후, `Export` 버튼을 클릭하여 숫자 배열이 나오는 것을 확인하세요.
3. Quartus II 프로그램을 실행한 다음 `QuardruffleBuffer.qdf`를 로드하여 스크린샷과 같이 나오는지 확인하세요.
    - 레포지토리 내 `SonicSurface/Firmware/FPGA primary/QuardruffleBuffer.qdf` 경로에 존재합니다.
4. `Distribute` 패널을 더블 클릭한 다음, `0,0,0, ...` 부분을 2에서 복사한 숫자 배열로 덮어씌우세요.
5. 컴파일 버튼(▶)을 눌러 `.sof` 파일을 생성한 다음, 상단 메뉴 중 `File` > `Convert Programming Files...`을 클릭하세요.
6. `Programming file type:`을 `JTAG Indirect Configuration File (.jic)`으로, `Configuration device: `를 `EPSC16`으로 설정하세요. 그런 다음, 하단 우측의 `Add Device...` 버튼을 눌러 `cyclone IV E, EP4CE6` 기기를 추가하세요. SOF Data 항목에서 `Add File...` 버튼을 누른 후 아까 생성했던 sof 파일을 추가하세요.
7. `Generate` 버튼을 눌러 `output_file.jic` 파일을 생성하세요.
8. 생성한 JIC 파일을 4번 절차에서 진행했던 대로 업데이트합니다.


## 7. 단일 보드 공중부양 체크하기
### 7-1. 필요한 도구
- Apache NetBeans 소프트웨어
- Ultraino 소프트웨어
- 파워 서플라이

### 7-2. 절차
![](https://github.com/user-attachments/assets/a0e8d288-aca9-455d-bb89-3390df58a766)|![](https://github.com/user-attachments/assets/dc169907-13cf-42a7-88d3-99e11919874f)|
---|---|

1. 보드를 16cm 정도로 높이세요. 6-2-1 절차대로 Ultraino 소프트웨어를 실행한 후, 0.16m(16cm) 높이에 슬라이스를 추가하세요.
    - 보드 1개만으로도 파티클(EPS 입자)을 공중에 띄울 수 있습니다.
    - 슬라이스 추가 이전에 기기를 연결하세요.
2. 슬라이스를 클릭한 후, 아무 지점이나 클릭하여 파티클을 부양하는 지점을 형성하세요.
3. 지점에 EPS 입자를 위치시켜 공중에 띄워지는지 확인하세요.
    - YouTube 영상에서는 입자 여러 개를 띄워 동시에 이동시킬 수 있으니 참고하길 바랍니다.


## 8. 이중 보드 공중부양 체크하기
- 보드 2개로 공중부양 가능하며, 보드 1개보다 위치를 더 정확히 잡을 수 있습니다.

### 8-1. 필요한 도구
- Apache NetBeans 소프트웨어
- Ultraino 소프트웨어
- 파워 서플라이
- 어레이 지지대(알루미늄, 플라스틱 등)
  - 3D 프린터로 [지지대](https://github.com/AlpacaParker4592/SonicSurface/tree/main/Mech/two%20arrays%20support)를 인쇄하거나 알루미늄 지지대와 MDF 판자 등을 이용하여 지지대를 만드세요.
  - 페이지 필자는 후자를 추천합니다.

### 8-2. 절차
![](https://github.com/user-attachments/assets/7aa9e48f-980e-4a5d-85bb-344b78f3dd9a)|![](https://github.com/user-attachments/assets/6d087aff-d139-444e-94fe-24c26c4549cc)|
---|---|

1. Bottom 보드로 쓸 어레이를 하나 더 만드세요. 단, FPGA에는 [Secondary 파일](https://github.com/AlpacaParker4592/SonicSurface/blob/main/Firmware/FPGASecondaryNoCalib.jic)을 업로드해야 합니다.
2. 6-2-1 절차대로 Ultraino 소프트웨어를 실행하되, `emptyboard.xml.gz` 대신 [`twoOpposedArrays.xml.gz
`](https://github.com/AlpacaParker4592/SonicSurface/blob/main/Simulations/twoOpposedArrays.xml.gz)을 로드하세요.
3. 파워 서플라이를 통해 좌측 그림처럼 연결한 보드가 잘 작동되는지 확인하길 바랍니다.
    - `T`: Top쪽 어레이 선택, `B`: Bottom쪽 어레이 선택, `W`: 스위치 ON, `S`: 스위치 OFF
4. 시험삼아 부양 포인트 4개를 생성한 후, EPS 파티클을 해당 지점에 위치시키세요.
    - 길이 파악을 위해 자를 사용해도 됩니다. 소프트웨어를 조작하여 해당 파티클이 3D 상에서 잘 움직이는지 확인하세요.