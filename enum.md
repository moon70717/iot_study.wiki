enum으로 생성을 하여야 쓸수있다

* 그냥 h1,h2;  요런식으로 선언하면됨
* 값을 넣을거면 h1("값이다");이런식으로 한뒤 선언자에서 설정을 해줘야됨
* final private String name;
	
	private Table(String name) {
		this.name=name;
	}
* 요렇게!
* values()로 해당하는 enum의 값들을 반환받을수 있다.