> # Annotation
## @Component
* Annotation 방식을 사용할때는 사용할 클래스의 이름위에 @Component를 입력하여 환경설정과 관련된 클래스임을 명시시켜준다
* component-scan, annotation-config, annotation-driven 이 3가지 방식으로 읽어올수있고 현재 사용한건 scan
* @Component("id")이런식으로 id를 지정할수도 있다.
* id를 지정한 다음에는 getBean("id")로 해당되는것을 가져올수있다
### 태그들
* @Autowired
해당되는 타입의 값들 자동연결(배열일시 자동으로 넣어줌)
* @Qualifier("aaa")
해당되는 타입이 중복될시(배열이 아닐때) 원하는 값을 지정
* Component는 보통 DTO에 사용함
* 3.1이후에는  @Named를 사용하는 추세
## context:component-scan
* <context:component-scan base-package="path"/>
* 이 형식으로 읽어오며 path 밑에있는 모든 것들을 읽어온다.
## filter
* <context:exclude-filter type="annotation" expression=""/>
* <context:include-filter type="annotation" expression=""/>
* 이렇게 2개로 사용할 범위를 지정할수 있다.

엄밀히 말하면 어노테이션은 @붙이고 쓰는것들을 말하는거
> # XML
*  bean id="developer" class="com.iot.spring.dev.Developer"></bean   (앞뒤에 <, > 붙여야됨)
* 이런 형식으로 각각의 bean을 읽어온다.
## property
* bean에 값을 입력해 줄려면 property를 이용하여 set 클래스의 이름을 name=""으로 넣어주면 된다
* 예)
bean id="one" class="com.iot.spring.two.First">
		property name="name1" value="68">
		</property
	</bean
*  setName1(String nana){
this.nana=nana;
}
* 이럴 경우에는 name="name1"으로 넣어주면 된다
* 값을 직접 넣을때는 value=""로
* 딴 bean을 참조하여 넣을떄는 ref=""로 하여야 된다
## constructor-arg
* 생성자가 존재할 경우에는 constructor-arg를 사용해주면 된다.
* <constructor-arg ref="value"/>형식으로 넣어주면 되며 다른 bean 파일을 참조할수있다.