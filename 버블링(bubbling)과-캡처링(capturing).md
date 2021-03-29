# 버블링과 캡처링을 사용한 index.html 메뉴 구현   
```
참조 파일 : comm-header.html, src/comm-header.js  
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
gnvNavLi.forEach(function (userItem) {
  userItem.addEventListener('mouseenter', mouseEntEvent);
});

function mouseEntEvent(event) {
  console.log(event.target);
  gnvSub.style.display = 'block';
  gnvNavLi.style.cssText = 'border-bottom: 3px solid #111';
}