
````markdown
# GPTScore 환경 설정 안내

## 1. Conda 환경 생성

```bash
conda create -n gptscore
````

## 2. 필요 패키지 설치

```bash
pip install -r requirements.txt
```
```
```

# API KEY Required for implementation

```bash
score_d2t.py => line 342 
parser.add_argument('--api_key', type=str, default='YOUR-API-KEY', required=False, help='YOUR-API-KEY')
```
```
```
