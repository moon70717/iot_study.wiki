enum으로 생성을 하여야 쓸수있다

* 그냥 h1,h2;  요런식으로 선언하면됨
* 값을 넣을거면 h1("값이다");이런식으로 한뒤 선언자에서 설정을 해줘야됨
* final private String name;
	
	private Table(String name) {
		this.name=name;
	}
* 요렇게!
## 메소드들
* values()로 해당하는 enum의 값들을 반환받을수 있다.
* valueOf("value")로는 value와 일치하는 이름을 가진 원소를 리턴함, 없으면 에러
* ordinal() 원소에 열거된 순서를 정수값으로 전달, 해당하는 이름이 없으면 리턴하지않음

_[참조](https://opentutorials.org/module/1226/8025)_
