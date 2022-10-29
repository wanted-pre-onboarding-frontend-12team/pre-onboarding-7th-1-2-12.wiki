## 이번 과제에 신경 쓴 것

### 1. 팀원들이 이전 과제보다 원할한 과제 진행을 할 수 있는 방법에 대한 고민.

+ 앞선 [1차 과제](https://github.com/wanted-pre-onboarding-frontend-12team/assignment-1-team12)는 [사전 과제](https://github.com/walking-sunset/selection-task)를 기존에 구현했기 떄문에 3일 주기의 과제기간안에 서로 각자 모든 요구사항을 구현해보고 Best Practice 를 뽑아낼 수 있었습니다.

+ 하지만 어번 2차 과제부터는 기업 과제에 들어가면서 새로운 요구사항을 요구사항 분석부터 구현까지 완료하는 것을 3일 안에 끝내야 합니다. 이러한 상황에선 기존의 A부터 Z까지 각자 모두 구현해보고 논의하는 방식은 맞지 않겠단 판단이 들었습니다.

+ 따라서, 이번 과제에는 `동료 학습` 을 `요구사항 분석 단계`에서 진행을 하고, 논의를 통해 태스크를 도출한 뒤 개발 단계에서 분업을 진행하는 방식으로 제안을 했습니다. 요구사항 분석 단계는 다음 방식을 제안했습니다.

  + 요구사항 문서를 보고 `도메인 관점`과 `UI 관점`에서 각각 팀원을 나눠 분석하는 시간을 갖고 취합하는 과정을 진행했습니다. (in. [Assignment 2 - FigJam](https://www.figma.com/file/as4ETRLKXZKBsfxH3q9NNe/Assignment-2---%EC%9A%94%EA%B5%AC%EC%82%AC%ED%95%AD-%EB%B6%84%EC%84%9D?node-id=1%3A107))

  + 실제 구현할 UI 프로토타입을 제작하고, 이를 기반으로 컴포넌트를 설계하고 구현했습니다. (in. [Assignment 2 - Figma](https://www.figma.com/file/0zmJkpYLvxIgg0NUWoLPpf/Assignment-2---%EA%B9%83%ED%97%99-%EB%A0%88%ED%8F%AC%EC%A7%80%ED%86%A0%EB%A6%AC-%EC%9D%B4%EC%8A%88-%EC%A1%B0%ED%9A%8C-%ED%8E%98%EC%9D%B4%EC%A7%80?node-id=0%3A1))

### 2. 자동화에 대한 고민.

+ 짧은 기간 동안 여러 이슈 및 PR(Pull Request)이 발생하는 상황에서 일일히 레포지토리 업데이트 사항을 확인하는 것이 번거롭다는 의견을 받았습니다. 이에 대한 해결책으로 커뮤니케이션 창구로 사용하고 있는 `Discord` 에 `Webhook` 을 연결해서 Code Push 및 Issue, PR 에 대한 알림을 받아볼 수 있도록 제공했습니다. ([참고 레퍼런스](https://velog.io/@thyoondev/Github%EA%B3%BC-Discord-Webhook-%EC%97%B0%EB%8F%99%ED%95%98%EA%B8%B0))

### 3. 브랜치 보호에 대한 고민.

+ 앞서 언급한 1차 과제는 본 교육 멘토 주관 과제였습니다. 따라서, 행여나 프로젝트 브랜치 중 Production 레벨의 브랜치에 실수로 Code Push 가 발생할 경우, 좋은 상황은 아니지만 `그럴 수 있지.` 라는 생각을 가질 순 있다 생각했습니다.

+ 2차 과제부터는 `기업 과제` 이기 때문에 신중하게 프로젝트를 관리할 필요성을 느꼈고, 함께 개발하는 우리 모두가 사람이기 때문에 휴먼 에러를 발생할 여지가 크다고 생각했습니다. 결과적으로 `Branch Protection Rule` 을 기본적인 옵션부터 적용해서 더 이상, 민감한 브랜치로 Direct Push 는 진행되지 않고 안전하게 브랜치 관리를 할 수 있게 되었습니다. ([참고 레퍼런스](https://kotlinworld.com/292))