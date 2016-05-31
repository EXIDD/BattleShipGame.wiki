
역사
2012년 AngularJS 버전 1.0이 릴리즈 되었다.
구글의 미스코 헤버리가 2009년 AngularJS에서 일을 시작했다
이 아이디어가 모습을 들어내기 시작하면서 구글에서 정식으로 지원을 하고 있다
소개
AngularJS는 자바스크립트 프레임워크이다. 이것은 <script> 태그를 HTML 페이지에 추가 할 수 있다
AngularJS는 지시자(directive)로 HTML 속성을 확장하며, 표현식(expressoins)를 통해 HTML에 데이터를 바인딩한다.
자바스크립트 프레임워크
자바스크립트에 쓰여진 라이브러리
자바스크립트 파일로 배포가 되고, 스크립트 태그로 웹페이지에 추가가 된다.
<scriptsrc="http://ajax.googleapis.com/ajax/libs/angularjs/1.4.8/angular.min.js"></script>

HTML을 확장
ng-app 지시자는 어플리케이션을 명시한다.
ng-model 지시자는 어플리케이션의 데이터를 위한 HTML 컨트롤들(input, select, textarea)의 값을 바인딩한다.
ng-bind 지시자는 HTML 뷰를 위한 애플리케이션을 바인드한다.
<!DOCTYPE html>
<html>
<scriptsrc="http://ajax.googleapis.com/ajax/libs/angularjs/1.4.8/angular.min.js"></script>
<body>

<div ng-app="">
 	<p>Name: <input type="text" ng-model="name"></p>
 	<p ng-bind="name"></p>
</div>

</body>
</html>


지시자

지시자는 ng 접두어가 있는 HTML 속성이다.
ng-init 지시자는 애플리케이션 변수들의 값을 초기화한다.
<div ng-app="" ng-init="firstName='John'">

<p>The name is <span ng-bind="firstName"></span></p>

</div>

표현식
중괄호 두개를 이용하여 표현식을 생성 : {{expression}}
<!DOCTYPE html>
<html>
<scriptsrc="http://ajax.googleapis.com/ajax/libs/angularjs/1.4.8/angular.min.js"></script>
<body>

<div ng-app="">
 	<p>My first expression: {{ 5 + 5 }}</p>
</div>

</body>
</html>

애플리케이션
module은 애플리케이션을 정의한다
controller는 애플리케이션을 컨트롤한다
np-app 지시자는 애플리케이션을 정의한다. ng-controller 지시자는 컨트롤러를 정의한다.
<div ng-app="myApp" ng-controller="myCtrl">

First Name: <input type="text" ng-model="firstName"><br>
Last Name: <input type="text" ng-model="lastName"><br>
<br>
Full Name: {{firstName + " " + lastName}}

</div>

<script>
var app = angular.module('myApp', []);
app.controller('myCtrl', function($scope) {
    $scope.firstName= "John";
    $scope.lastName= "Doe";
});
</script>
