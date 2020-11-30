# 이곳으로 오는 방법
https://bit.ly/aws-node

# 수업순서
- github.com 에 저장소를 만듭니다.  
  - 저정소명 : nodejs-on-aws
  - 저장소는 Public으로 지정해주세요.
- github.com 에 아래와 같은 소스코드를 만듭니다.  

index.html
```html
<h1><a href="index.html">WEB</a></h1>
<ul>
    <li><a href="html.html">html</a></li>
    <li><a href="nodejs.html">nodejs</a></li>
    <li><a href="mysql.html">mysql</a></li>
</ul>
<h2>Welcome</h2>
Hello WEB!!
```
html.html
```html
<h1><a href="index.html">WEB</a></h1>
<ul>
    <li><a href="html.html">html</a></li>
    <li><a href="nodejs.html">nodejs</a></li>
    <li><a href="mysql.html">mysql</a></li>
</ul>
<h2>html</h2>
HTML is hypertext markup language
```
- EC2 인스턴스를 만듭니다. 
- `git clone 저장소 주소`을 입력해서 저장소를 서버로 deploy합니다. 
- `sudo apt update`
- `sudo apt install nodejs npm`
- `npm install --global local-web-server`
- `sudo ws --port 80`

- nodejs를 이용한 최소한의 구현을 해봅시다.   
  
1.js  
```js
var http = require('http');
var app = http.createServer(function(request,response){
    response.end(`
    <h1><a href="index.html">WEB</a></h1>
    <ul>
        <li><a href="html.html">html</a></li>
        <li><a href="nodejs.html">nodejs</a></li>
        <li><a href="mysql.html">mysql</a></li>
    </ul>
    <h2>Welcome</h2>
    Hello WEB!!    
    `);
});
app.listen(80);
```
