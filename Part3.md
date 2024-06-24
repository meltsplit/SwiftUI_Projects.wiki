# Ch 1
- SwiftUI 장점
  - 선언적 구문
  - Modifier Chaining 조합을 통한 구현
- SwiftUI 단점
  - UIKit 완벽하게 대체 불가
    - UIKit을 SwiftUI로 감싸서 쓰곤 함.
- SwiftUI 의 View Layout 결정 원리
- SwiftUI 의 Property Wrappers
  - 특정한 기능을 재사용하기 위해
- Property Wrappers
  - @State
  - @Binding
  - ObservableObject
  - @Published
  - @StateObject
  - @Environment
  - @EnvironmentObject

### @State
- SwiftUI 상태 처리 방법

### @Binding
- 상위 State 변수를 전달받아 하위뷰에서 캐치해 변화 감지 및 연결
- 소유권이 및 저장공간이 없음

### ObservableObject
- 클래스 프로토콜로 관찰하는 어떠한 값이 변경되면 변경사항을 알려줌
- 뷰에서 인스턴스 변화를 감시하기 위해 뷰모델 객체로 생성할 때 사용 가능

### @Published
- ObservableObject를 구현한 클래스 내 프로퍼티 선언시 사용
- objectWillChange.send() 기능을 @Published 프로퍼티

### @ObservedObject
- 뷰에서 ObservableObject 타입의 인스턴스 선언시 사용
- ObservableObject의 값이 업데이트 되면 뷰를 업데이트
- 뷰 렌더링시 인스턴스 초기화 된다.

### @StateObject
- 뷰에서 ObservableObject 타입의 인스턴스 선언시 사용
- 뷰마다 하나의 인스턴스 생성, 뷰 사라지기 전까지 같은 인스턴스 유지
- @ObserveredObject의 뷰 렌더링시 인스턴스 초기화 이슈 해결
- 매번 인스턴스가 새롭게 주입받는 것이 아닌, 최초 생성 선언시에 @StateObject를 사용하는 것이 적절한 방법

### @Environment
- 미리 정의되어 있는 시스템 공유 데이터
- 사용하려는 공유 데이터의 이름을 ketPath로 전달하여 사용
- 시스템 공유데이터는 가변하기에 var로 선언 필요
- 뷰가 생성되는 시점에 값이 자동으로 초기화됨

### @EnvironmentObject
- ObservableObject를 통해 구현된 타입의 인스턴스를 전역적으로 공유하여 사용
- 앱 전역에서 공통으로 사용할 데이터를 주입 및 사용
- 데이터를 공유하는 강력한 도구이지만, 데이터 의존성 문제 발생 가능

- SwiftUI에서 중요한건 데이터 바인딩을 위한 MVVM이 아닌 적절한 상태관리를 위한 구조 사용이 필요
- 프로퍼티래퍼로 이미 View+ViewModel의 역할을 하기에 데이터 바인딩 관점 보단 비즈니스로직 분리 및 상태관리에 집중하자.

# Ch 2
### Text
- font
- bold
- lineLimit
- foregroundColor
- background
- strikethrough : ~찍찍~
- monospaced : 모든 문자가 동일한 가로폭 통일
# Ch 3
# Ch 4
# Ch 5
# Ch 6
# Ch 7
# Ch 8
# Ch 9