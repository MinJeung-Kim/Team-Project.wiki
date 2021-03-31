# 버블링과 캡처링을 사용한 index.html 메뉴 구현   
```
참조 파일 : comm-header.html, src/comm-header-menu.js  
참고 사이트 : https://developer.mozilla.org/en-US/docs/Web/API/Element/mouseover_event
``` 
<br/>

## ✨ 버블링 or 캡처링 이벤트 알기
![image](https://user-images.githubusercontent.com/79193369/113079352-d45d9680-920f-11eb-9647-21c270d03a14.png)
<hr/>

![image](https://user-images.githubusercontent.com/79193369/113079361-d9bae100-920f-11eb-83e8-23c51d487639.png)

 
<h2>

```diff 
! 버블링 
- 자식 요소에 할당된 핸들러가 부모 요소와 조상 요소까지 동작. 

``` 
</h2> 

![image](https://user-images.githubusercontent.com/79193369/112795067-f259b880-90a2-11eb-9e13-54367bfe231e.png)

<br/>

<h2>

```diff
> 마우스를 메뉴에 올렸을 때 하위 메뉴 펼쳐지기
```

</h2>

```javascript

// 자식 요소에 일일이 등록 했을 때
const gnvNavLi = document.querySelectorAll('.gnv__nav > li');

gnvNavLi.forEach(function (userItem) {
  userItem.addEventListener('mouseenter', mouseEntEvent);
});

// 버블링을 이용한 이벤트 핸들러 제어
const gnvNav = document.querySelector('.gnv__nav');

gnvNav.addEventListener('mouseover', mouseOverEvent);

```
<br/> 
 
+ 부모 요소에 이벤트 핸들러를 등록해 놓으면 자식 요소인 ```.gnv__nav > li```요소들에 하나하나 중복 이벤트를 등록하지 않아도 동작 됨.
<br/> 
<hr/>
<h2>

```diff 
! 캡처링
- 버블링과 반대 개념으로 조상 요소에 할당된 핸들러가 자식 요소까지 동작. 

``` 
</h2> 

```javascript
const gnvSub = document.querySelector('.gnv-sub');

gnvSub.addEventListener('mouseleave', mouseLeaveEvent);

function mouseLeaveEvent() {
  gnvSub.style.display = 'none'; 
}
```
<br/> 

![CVDM5cw02f](https://user-images.githubusercontent.com/79193369/112797005-becc5d80-90a5-11eb-84ee-3b48e3d33958.gif)

<br/> 

참조 사이트 : [버블링과 캡처링](https://ko.javascript.info/bubbling-and-capturing)