# Rules

### 1. Branch

#### &nbsp;&nbsp;&nbsp;Branch Name

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; **member/{memberName}** : 개인 공부 내용 정리 브랜치

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; **summary** : 그룹 스터디 진행 후 결과 및 내용 요약 브랜치


#### &nbsp;&nbsp;&nbsp;Branch Flow
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; **member/{memberName}&nbsp;&nbsp;→&nbsp;&nbsp;main&nbsp;&nbsp;→&nbsp;&nbsp;summary&nbsp;&nbsp;→&nbsp;&nbsp;main**

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 1. **member/{memberName} → main** : 개인 스터디 내용 **PR**.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 2. **main → summary** : main브랜치에서 sumarry브랜치 생성.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 3. **summary → main** : 그룹 스터디 결과 및 내용 요약 후 **PR**.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; _* summary 브랜치는 PR 완료 후 삭제_

<br>
<br>

### 2. Issue
#### &nbsp;&nbsp;&nbsp;금주 스터디 계획 작성
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Title : [n차] {subject} &nbsp;&nbsp; * n차시 스터디 학습주제

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Description &nbsp;&nbsp; * n차시 스터디 학습목표

#### &nbsp;&nbsp;&nbsp;개인 스터디 진행 계획 작성

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Title : {topic} &nbsp;&nbsp; * 스터디할 내용 간단하게 적기

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Description &nbsp;&nbsp; * 스터디 세부사항 (optional)

#### &nbsp;&nbsp;&nbsp;질문 작성

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Title : {topic} &nbsp;&nbsp; * 질문 주제 작성

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Label : Question

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Description &nbsp;&nbsp; * 세부 질문 작성