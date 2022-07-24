## insertNewObject vs init(context:)

> 코어데이터의 객체를 초기화하는 방법이 여러가지 방법이 있다는 것을 알게되었는데, 이 방법들이 어떤 차이가 있는지 궁금해서 찾아보았다.

&nbsp;

insertNewObject의 [공식문서](https://developer.apple.com/documentation/coredata/nsentitydescription/1425093-insertnewobject)를 확인해보면...

<img src="https://i.imgur.com/6tu3XwR.png" width="800">

* Discussion에서 이니셜라이저로 초기화하는 것과 어떤 것이 다른건지 설명해주는 듯한 문구가 적혀있었다.
* stackoverflow를 참고하여 찾아본 결과, 둘다 객체를 초기화 하는데 있어서 큰 차이가 없고, 버전에 따라 추가적인 초기화 방법이 생겨난 것으로 이해했다.

---

* 참고링크
    * https://developer.apple.com/documentation/coredata/nsentitydescription/1425093-insertnewobject
    * https://stackoverflow.com/questions/41043450/core-data-what-difference-between-insertnewobject-vs-designated-initializer
    