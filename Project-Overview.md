# 프로젝트 목적
 > Windows(native)와 macOS 운영체제에서 Microsoft사의 Excel 형식으로 저장된 파일에서 Excel의 각 셀에  고유의 서식/수식/메모가 지정되어 있더라도 이를 보존하면서도 파이썬으로 cell 값들을 조작하는 방법을 실습용으로 구현한 프로젝트입니다.


# xlwings 패키지
> 엑셀의 수식/서식/메모를 변경하지 않고 셀 값들만 변경할려면 엑셀객체에 api 접근하는 방법이 이용된다 합니다.   
> 가용한 방법들은 아래와 같습니다.   
![alt text](image.png)

> 이 방법들 중에서 Windows와 macOS에서 모두 가능한 방법인 Python + xlwings를 선택해서 아래의 실습을 진행하코자 합니다.

# Jupyter Notebook 환경
> 이 프로젝트에서는 Jupyter Notebook 환경에서 xlwings 패키지를 이용하여 엑셀파일을 다루는 방법을 실습합니다.   
> Jupyter Notebook 환경은 Quarto 문서환경과 유사하게 코드셀 단위로 코드를 실행할 수 있기 때문에 교육적인 목적에 적합합니다.   

## Jupyter Notebook in vs code
> vs code 편집기 내에서 Jupyter Notebook 환경을 지원하기 위해 Python 확장자와 Jupyter 확장자를 설치하도록 Project-Setup-Guide.md에 안내되어 있습니다.   
> 또한 pip 명령어로 필요한 ipykernel 패키지는 프로젝트에 설치되도록 requirements.txt에 이미 반영되어 있습니다.   
> 이 방법은 가볍고, vs code 내에서 *.ipynb 파일을 직접 편집하고 셀 단위로 실행할 수 있어 장점이 많지만, 저자의 경우에서 vs code가 가상환경 자동활성화가 되지 않고 이로인해 kernel 연결오류가 발생하기도 하여 다른 대안도 필요하다 판단하였습니다.   
> 그래서 아래의 Jupyter lab 환경도 프로젝트에서 사용할 수 있도록 하였습니다.   

## Jupyter Lab 환경
> Jupyter Lab 환경은 Jupyter Notebook의 차세대 인터페이스로, 브라우저 기반의 통합 개발 환경(IDE)입니다.   
> Jupyter Lab 환경에서는 노트북, 코드 편집기, 터미널 등을 하나의 인터페이스에서 사용할 수 있어 생산성이 향상됩니다.   
> Jupyter Lab 환경을 사용하기 위해 Jupyter Lab 패키지를 프로젝트 가상환경에 설치되도록 requirements.txt에 반영해 두었습니다.   
> Jupyter Lab 환경을 실행하려면 터미널에서 다음 명령어를 입력합니다.
``` cmd
jupyter lab
``` 

## Linux 운영체제 지원 불가
> xlwings패키지는 Windows와 macOS 운영체제에서만 엑셀 애플리케이션을 구동시킬 수 있기 때문에 Linux 운영체제에서는 지원되지 않는다는 제한점이 있습니다. 하지만 어떻게보면 원래 Linux 시용자는 원래 엑셀파일을 사용할 수 없었기 때문에 큰 제약은 아닐 수 있습니다.

## 실습용 실행파일
> 실습용 실행파일은 scripts 폴더에 위치하며, xlwings.ipynb입니다. 