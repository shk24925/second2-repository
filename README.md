# 오픈소스SW기초

#### 20210210 김상훈

- 각 과제별로 실습한 내용에 대한 최종 결과 보고서를 제출

- 보고서는 완전한 서술형 문장으로 기술되어야 하며 아래의 양식을 따름

   - 문제 분석: 제시된 문제의 정의와 개요를 포함하여 포괄적으로 분석
       - Conda를 활용하여 오픈소스 프로젝트의 실행 환경을 구축하고 사진을 분석하는 과제이다. GitHub에서 오픈소스 프로젝트를 복제한 다음에 프로젝트 실행에 필요한 패키지들을 설치하여 독립적인 가상 환경을 구성해야 한다. 
   
   - 실습 목표: 본 실습에서 중점을 두어 해결하고자 하였던 과제 목표에 대해 서술
       - Conda의 가상 환경 관리 및 패키지 관리 명령어를 숙지하고 오픈소스 프로젝트에 필요한 Python 버전과 패키지 라이브러리를 설치하여 실행 환경을 구축하는 것을 목표로 한다. 구축한 가상 환경에서 새로운 이미지 5개에 대한 분류를 수행하고 분류 결과를 비교하여 모델의 동작을 확인한다.
   
   - 실습 내용: 실습한 내용과 결과에 대해 가능한 구체적으로 서술

실습 결과 화면(Screenshot)을 설명과 함께 반드시 첨부



<img width="941" height="260" alt="4" src="https://github.com/user-attachments/assets/d78e2f8a-cd17-455c-a068-604ac768e4e9" />

오픈소스 프로젝트를 로컬 환경으로 복제했다. 

---

<img width="928" height="477" alt="3" src="https://github.com/user-attachments/assets/135804ab-9743-4c44-8962-262727d7f140" />

파이썬 3.12 버전으로 timm2라는 이름으로 가상환경 생성했다.

---


<img width="950" height="506" alt="5" src="https://github.com/user-attachments/assets/a974619b-e01e-489e-aad6-5f65cd7bf359" />

requirements.txt 파일에 명시된 python 패키지 라이브러리들을 설치했다.

---

<img width="952" height="453" alt="6" src="https://github.com/user-attachments/assets/cd457155-460c-40e9-9999-7f6735d774ef" />

사전에 학습된 모델을 사용하여 이미지들을 분류하고 각각의 이미지들에 대해 확률이 높은 5가지를 출력하는 명령어다.

---

<img width="832" height="797" alt="7" src="https://github.com/user-attachments/assets/ea003fac-b3ba-43cf-9cdd-770db31b7500" />

<img width="887" height="747" alt="8" src="https://github.com/user-attachments/assets/0db3333d-ec1d-4bcf-8408-481f51a28343" />

<img width="940" height="420" alt="9" src="https://github.com/user-attachments/assets/004132b0-24b6-430b-8fb5-1ba0d3e1bba7" />

barometer, goldfinch, library, parachute, thunder snake 모두 정상적으로 분류됐으나 thunder snake는 뱀 종류 간의 외형적 유사성으로 인해 정확도가 낮게 나왔다.

---

  - 결과 고찰: 자유롭게 서술
  
    예1) 실습에서 사용한 각 명령어의 의미와 기능에 대해 분석하여 서술
    
        git clone [오픈소스 주소] : 오픈소스 프로젝트를 로컬 환경으로 복제하는 명령어다.

        conda create –n test python=3.9 : 'test'라는 이름을 갖는 가상 환경 생성 시 파이썬 3.9 버전 라이브러리를 설치하는 명령어다.

        conda activate test_env : 'test_env' 가상 환경을 활성화하는 명령어다.
    
        pip install –r requirements.txt : 프로젝트에 필요한 패키치를 설치하는 명령어다.
    
    
    
    예2) 실습 시 어려웠던 점은 무엇이며 어떻게 해결하였는가에 대해 설명

        readme를 작성하는데 습관적으로 한 줄만 띄어서 줄이 붙어서 출력하는 현상이 반복됐다.

        이를 해결하기 위해서 귀찮더라도 한 줄씩 작성하고 preview 확인하고 작성하는 방식으로 바꿨더니 실수가 확연히 줄어들었다.
