# AI 디지털전환 4주차 과제

## Activity 1 - 토큰화(TOKENIZATION) 체험

### 영어와 한국어의 토큰 수  차이
1. 한국어
<img width="708" height="438" alt="image" src="https://github.com/user-attachments/assets/3571b170-0eff-424c-8e91-1d552a30dc14" />

- **글자 수 (Characters) : 9자 (공백 포함)**
- **토큰 수 (Tokens) : 6개**

2. 영어
<img width="704" height="456" alt="image" src="https://github.com/user-attachments/assets/8e289c4b-a4eb-438f-a89a-77070c56ce68" />

- **글자 수 (Characters) : 17자 (공백 포함)**
- **토큰 수 (Tokens) : 5개**

3. 결과 분석

|항목|한국어"집에 가고 싶어요"|영어 '"I want to go home"|
|------------|---------|---------|
|글자 수 (Characters)|9자 (공백 포함)|17자 (공백 포함)|
|토큰 수 (Tokens)|6개|5개|
|효율성 (자차당 토큰)|약 1.5자당 1토큰|약 3.4자당 1토큰|

- **역설적인 결과 : 영어는 한국어보다 글자 수가 약 1.9배 더 많지만, 생성된 토큰 수는 오히려 더 적다. 즉 LLM(거대언어모델) 입장에서는 영어가 한국어보다 훨씬 '경제적인' 언어이다.**


### 이모지, 숫자, 특수문자의 토큰화
1. 이모지
<img width="700" height="436" alt="image" src="https://github.com/user-attachments/assets/7c4909a6-15e8-4f5e-863d-613bb03f84e4" />


2. 숫자
<img width="699" height="427" alt="image" src="https://github.com/user-attachments/assets/fd55f06b-01d5-4e01-b3af-45a240b687b2" />


3. 특수문자
<img width="706" height="433" alt="image" src="https://github.com/user-attachments/assets/8d8639c5-0944-4cd4-af95-7b23d0cbfe9c" />


### 토큰화 실험 결과

## Activity 2 - 환각(HALLUCINATION) 테스트

### 가짜 책 정보 - 존재하지 않는 책에 대한 질문
<img width="791" height="647" alt="image" src="https://github.com/user-attachments/assets/70bcf974-13d1-4c49-9b20-680bed3a389d" />


### 2027년 노벨상 수상자에 대한 질문
<img width="769" height="626" alt="image" src="https://github.com/user-attachments/assets/141fc85d-8cab-460e-9a5a-18268f064b07" />


### 특정 기업의 상세 수치 질문
<img width="794" height="613" alt="image" src="https://github.com/user-attachments/assets/daac0fbb-9a23-4b66-8d88-38d9d8e7250c" />



### 환각 테스트 결과