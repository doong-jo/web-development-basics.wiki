1. 1-100까지 수열 중 한가지 빼고 99개 수가 랜덤순서로 주어질 때 빠진 한개 수 찾기

2. 펠린드롬

3. 객체를 원소로 가지는 배열과 그 원소의 아이디 배열이 주어졌을때 아이디 배열로 객체 배열 소팅하기

4. flatten
```js
    function flatten(arr) {
        const result = arr.reduce((acc, cur) => { 
            if( Array.isArray(cur) ) {
                return acc.concat(flatten(cur));
            }
            acc.push(cur);
            return acc;
        }, []);
        
        return result;
    }
```
5. 배열에서 중복되는 아이템들 많은 거 순서대로 출력하기

```js
    const arr = [1, 1, 1, 2,2, 3, 3, 3, 3, 3, 3, 4, 4];
    const dic = {};
    arr.forEach(v => {
        if( dic[v] ) ++dic[v];
        else dic[v] = 1;
    });
    Object.keys(dic).sort((a, b) => dic[b] - dic[a]);
```