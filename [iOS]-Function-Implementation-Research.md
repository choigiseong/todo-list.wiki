# [iOS JEJE, Cri]: Function Implementation Research
## *Function One* Container View
*컨테이너 뷰와 재사용성*
컨테이너 뷰는 재사용성과 챠일드 뷰컨트롤러를 두어서 View Controller를 좀 더 깔끔하게 정리할 수 있는 이점을 가진다.

재사용성은 서로 다른 씬에서 네이게이션 컨트롤러의 바와 탭바 컨트롤러의 바와 같이 서로 다른 화면에서도 똑같은 요소들을 embed 할 수 있다는 의미에서의 재사용성이고, View Controller의 코드 정리 측면에서는 앞서 말한 것과 같이 child 뷰 컨트롤러에 parent 뷰 컨트롤러의 코드를 이식할 수 있다.

## Drag and Drop ~~~