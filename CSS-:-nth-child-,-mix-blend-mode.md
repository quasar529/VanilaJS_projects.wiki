형제 사이에서의 순서에 따라 요소를 선택
EX)
>
`/* 목록의 두 번째 <li> 선택 */`

 `li:nth-child(2) { `

   `color: lime;`

 `}`

`/* 임의의 그룹에서 네 번째에 위치하는 모든 요소 선택 */`

`:nth-child(4n) {`

  `color: lime;`

`}`

_Text-Portrait_ 에선
`.container img:nth-child(2){`
    `mix-blend-mode: multiply;`
`}`
로 얼굴에 씌워질 text 파일을 선택하는데 사용

mix-blend-mode = 어느 요소의 콘텐츠가 자신의 배경 및 부모와 어떻게 혼합되어야 하는지 지정

multiply= the element is multiplied by the background and replaces the background color. The resulting color is always as dark as the background.

