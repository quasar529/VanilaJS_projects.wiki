배열의 모든 요소를 연결해 하나의 문자열로 만든다

ex) const temp= ['This', 'is', 'join'];

console.log(elements.join());
// expected output: "This,is,join"

console.log(elements.join(''));
// expected output: "Thisisjoin"

console.log(elements.join('-'));
// expected output: "This-is-join"

여기선 html을 리턴해야 하는데 중간중간에 , 가 있어서
join() 사용