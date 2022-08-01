# ⭐ Github Rule ⭐ 
> Gitflow Workflow에서는 항상 유지되는 메인 브랜치들(master, develop)과 일정 기간 동안만 유지되는 보조 브랜치들(feature, release, hotfix)을 포함하여 총 5가지의 브랜치를 사용한다.

> 현재 우리의 프로젝트 특징에 맞춰 (Master, Develop, Feature)만을 사용하여 Github Rule을 설정

<p align="center"><img width="50%" src="https://user-images.githubusercontent.com/80689317/182193025-069905f3-7e32-4497-9287-66502a2458f5.svg"/></p>

- Master / Main
  - 제품으로 출시될 수 있는 브랜치
  - 배포(Release) 이력을 관리하기 위해 사용. 배포 가능한 상태만을 관리
- Develop
  - 추가 기능들에 대한 통합 브랜치 역할, 기능 개발을 위한 브랜치들을 병합하기 위해 사용.
  - 배포 가능한 안정적인 상태라면 develop 브랜치를 'master' 브랜치에 병합(merge)을 한다.
  - 평소에는 이 브랜치를 기반으로 개발을 진행한다.
- Feature
  - 기능을 개발하는 브랜치
  - 새로운 기능 개발 및 버그 수정이 필요할 때마다 'develop' 브랜치로부터 분기
  - 작업은 기본적으로 공유할 필요는 없다. (자신의 로컬 저장소에서 관리)
  - 개발이 완료되면 'develop' 브랜치로 병합(merge)하여 다른 사람들과 공유한다.
    1. ‘develop’ 브랜치에서 새로운 기능에 대한 feature 브랜치를 분기한다.
    2. 새로운 기능에 대한 작업 수행한다.
    3. 작업이 끝나면 ‘develop’ 브랜치로 병합(merge)한다.
    4. 더 이상 필요하지 않은 feature 브랜치는 삭제한다.
    5. 새로운 기능에 대한 ‘feature’ 브랜치를 중앙 원격 저장소에 올린다.(push)
  - feature 브랜치 이름 정하기
    - master, develop, release-(RB_), or hotfix- 제외
    - [feature/기능요약] 형식을 추천 EX) feature/login
  - --no-ff 옵션
    - 새로운 커밋 객체를 만들어 ‘develop’ 브랜치에 merge 한다.
    - 이것은 ‘feature’ 브랜치에 존재하는 커밋 이력을 모두 합쳐서 하나의 새로운 커밋 객체를 만들어 ‘develop’ 브랜치로 병합(merge)하는 것이다.
---
## 참고 문서
https://gmlwjd9405.github.io/2018/05/11/types-of-git-branch.html <br>
https://www.atlassian.com/git/tutorials/comparing-workflows/gitflow-workflow



