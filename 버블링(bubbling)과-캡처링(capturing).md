# 버블링과 캡처링을 사용한 index.html 메뉴 구현   
```
참조 파일 : comm-header.html, src/comm-header-menu.js  
``` 

<br/> 
<h2>

```diff 
! 버블링 
- 자식 요소에 할당된 핸들러가 부모 요소와 조상 요소까지 동작. 

``` 
</h2> 

![image](https://user-images.githubusercontent.com/79193369/112795067-f259b880-90a2-11eb-9e13-54367bfe231e.png)


<h2>

```diff
> 마우스를 메뉴에 올렸을 때 하위 메뉴 펼쳐지기
```

</h2>

```javascript
const gnvNavLi = document.querySelectorAll('.gnv__nav > li');

gnvNavLi.forEach(function (userItem) {
  userItem.addEventListener('mouseenter', mouseEntEvent);
});

function mouseEntEvent() { 
  gnvSub.style.display = 'block'; 
}
```
<br/> 

+ 자식요소```.gnv__nav > li```에 이벤트 핸들러를 걸어 놓으면 버블링이 발생하여 마우스가 자식 요소 범위를 벗어나도 동작이 됨.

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