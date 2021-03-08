## CSS 작명 규칙 => BEM(Block Element Modifier)

        1. 하이픈(-) : 일반적인 작명
            형식) toggle-btn

        2. 언더바2번(__) : ~의 일부분
            형식) 부모__자식태그를 지칭하는 이름
                <div class="container">
                    <div class="container__item"></div>
                </div>
                
        3. 하이픈2번(--) : ~의 상태
            형식) 태그명--태그 상태
                btn--success