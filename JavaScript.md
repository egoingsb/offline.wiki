```javascript
<!DOCTYPE html>
<html>
    <body>
        <script>
            function dayNightMode(mode){
                if(mode === 'night'){
                    toNight();
                } else {
                    toDay();
                }
            }
            function toNight(){
                var anchors = document.querySelectorAll('a');
                var bgElm = document.querySelector('body');
                bgElm.style.backgroundColor='black';
                bgElm.style.color='white';
                document.querySelector('#dayNightBtn').value='day';                    
                for(var i=0; i<anchors.length; i++){
                    anchors[i].style.color='white';
                }
            }
            function toDay(){
                var anchors = document.querySelectorAll('a');
                var bgElm = document.querySelector('body');
                bgElm.style.backgroundColor='white';
                bgElm.style.color='black';    
                document.querySelector('#dayNightBtn').value='night';                
                for(var i=0; i<anchors.length; i++){
                    anchors[i].style.color='black';
                }
            }
        </script> 
        <input type="button" value="night" id="dayNightBtn" onclick="
            dayNightMode(this.value);
        ">
        <header>
            <h1><a href="index.html">web</a></h1>
        </header>
        <nav>
            <ol>
                <li><a href="1.html">html</a></li>
                <li><a href="2.html">css</a></li>
                <li><a href="3.html">js</a></li>
            </ol>
        </nav>
        <article>
            <h2>Welcome</h2>
            Lorem ipsum dolor sit amet consectetur adipisicing elit. Atque suscipit harum, beatae sapiente quae vitae eveniet ut tenetur dicta architecto repudiandae? Vero, porro odit sapiente possimus accusamus iste itaque iusto.
        </article>
    </body>
</html>
```