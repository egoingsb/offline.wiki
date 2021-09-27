# JavaScript 기본문법 예제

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

# Ajax + Restful API 예제

```
/app.py
/templates/index.html

pip3 install flask
python3 app.py
```

## python3 예제 - app.py
```python3
import random
from flask import Flask, request, redirect, send_from_directory, render_template, make_response, make_response, Response
import json
from flask_cors import CORS


import sqlite3
app = Flask(__name__)
CORS(app)

resp = Response()
resp.headers['Access-Control-Allow-Origin'] = '*'


@app.route('/topics', defaults={'topic_id':None}, methods=['GET', 'POST'])
@app.route('/topics/<topic_id>', methods=['PUT', 'GET', 'DELETE'])
def topics(topic_id):
    try:
        db = sqlite3.connect('topics.db')
        db.row_factory = sqlite3.Row
        cursor = db.cursor()
        cursor.execute("SELECT count(name) FROM sqlite_master WHERE type='table' AND name='topic'")
        if cursor.fetchone()[0] == 1:
            print('Table exist')
        else:
            sql = """
                CREATE TABLE "topic" (
                    "id"	INTEGER,
                    "title"	TEXT,
                    "body"	TEXT,
                    PRIMARY KEY("id" AUTOINCREMENT)
                )
            """
            cursor.execute(sql)
            db.commit()
        
        if request.method == 'GET':
            if topic_id == None:
                sql = "SELECT * FROM topic"
                cursor.execute(sql)
                topics = cursor.fetchall()
                output = []
                for topic in topics:
                    output.append({'id':topic['id'], 'title':topic['title']})
                resp.set_data(json.dumps(output))
                return resp
            else:
                sql = "SELECT * FROM topic WHERE id = "+str(topic_id)
                cursor.execute(sql)
                topic = cursor.fetchone()                
                output = json.dumps({'id':topic['id'], 'title':topic['title'], 'body':topic['body']})
                resp.set_data(output)
                return resp
        elif request.method == 'POST':
            form = request.get_json()
            sql = """
                INSERT INTO topic (title, body) 
                VALUES(
                    '%(title)s',
                    '%(body)s'
                )
                """ % {'title':form['title'], 'body':form['body']}
            cursor.execute(sql)
            db.commit()
            output = json.dumps({'id':cursor.lastrowid, 'title':form['title'], 'body':form['body'] })
            resp.set_data(output)
            return resp
        elif request.method == 'PUT':
            form = request.get_json()
            sql = """
                UPDATE topic SET 
                    title = '%(title)s', 
                    body = '%(body)s'
                WHERE id = '%(topic_id)s'
                """ % {'topic_id': topic_id, 'title':form['title'], 'body':form['body']}
            cursor.execute(sql)
            db.commit()
            output = json.dumps({'id':topic_id, 'title':form['title'], 'body':form['body'] })
            resp.set_data(output)
            return resp
        elif request.method == 'DELETE':
            sql = """
                DELETE FROM topic WHERE id = %(id)s            
                """ % {'id':topic_id}
            cursor.execute(sql)
            db.commit()
            output = json.dumps({'id':topic_id})
            resp.set_data(output)
            return resp
    except Exception as e:
        print('error', e)
    finally:
        cursor.close()
        db.close()



@app.route('/static/<path:path>')
def static_files(path):
    return send_from_directory('static', path)

@app.route('/', defaults={'path':None})
@app.route('/<path>')
def index(path):
    resp.set_data(render_template('index.html'))    
    return resp

if __name__ == '__main__':
	app.run(debug=True)

```

## html+javascript 예제 - index.html
```html
<html>
    <body>
        <h1><a href="/" onclick="
            event.preventDefault();
            nav();
            welcome();    
            history.pushState({}, 'Welcome', '/');
        ">WEB</a></h1>
        <ul>
            
        </ul>
        <article>
            
        </article>
        <ul id="control">
            
        </ul>
        <script>
            selected_id = null;
            function control(){
                var selected_control = '';
                if(selected_id){
                    selected_control = `
                        <li>
                            <input type="button" value="update" onclick="update();">
                        </li>
                        <li>
                            <input type="button" value="delete" onclick="delHandler();">
                        </li>
                    `;
                }                
                document.querySelector('#control').innerHTML = `
                <li>
                    <input type="button" value="create" onclick="create()">
                    ${selected_control}
                </li>
                
                `
            }
            function topicClickHandler(topic_id){
                event.preventDefault();
                topic(topic_id);
                control();
                history.pushState({}, 'topic', '/'+topic_id);
            }

            function nav(){
                fetch('/topics')
                .then(function(type){
                    return type.json();
                })
                .then(function(result){
                    var str = '';
                    for(var i=0; i<result.length; i++){
                        var r = result[i];
                        str = str + `<li><a onclick="
                            selected_id = ${r.id}
                            topicClickHandler(${r.id});    
                        " href="/create/${r.title}">${r.title}</a></li>`;
                    }
                    document.querySelector('ul').innerHTML = str;
                });
            }

            function topic(){
                fetch('/topics/'+selected_id)
                .then(function(type){
                    return type.json();
                })
                .then(function(result){
                    document.querySelector('article').innerHTML = `<h1>${result.title}</h1>${result.body}`;
                })
            }

            function welcome(){
                document.querySelector('article').innerHTML = `<h1>Welcome</h1>Hello, Front end`;
            }

            function delHandler(){
                fetch('/topics/'+selected_id, {method:'DELETE'})
                    .then(function(type){return type.json();})
                    .then(function(result){
                        nav();
                        welcome();
                    })
            }

            function createSubmitHandler(){
                event.preventDefault();
                var form = event.target;
                fetch('/topics', {
                        method:'POST',
                        body:JSON.stringify({
                            title:form.title.value,
                            body:form.body.value 
                        }),
                        headers:{
                            'Content-Type':'application/json'
                        }
                    })
                    .then(function(type){return type.json();})
                    .then(function(result){
                        nav();
                        selected_id = result.id;
                        topic(selected_id);
                    })
            }

            function create(){
                history.pushState({}, 'create', '/create');
                document.querySelector('article').innerHTML = `
                    <form action="/topics" method="POST" onsubmit="createSubmitHandler();">
                        <p><input type="text" name="title" placeholder="title"></p>
                        <p><input type="text" name="body" placeholder="body"></p>
                        <p><input type="submit"></p>
                    </form>
                `
            }

            function updateSubmitHandler(){
                event.preventDefault();
                var form = event.target;
                fetch('/topics/'+selected_id, {
                        method:'PUT',
                        body:JSON.stringify({
                            title:form.title.value,
                            body:form.body.value 
                        }),
                        headers:{
                            'Content-Type':'application/json'
                        }
                    })
                    .then(function(type){return type.json();})
                    .then(function(result){
                        nav();
                        selected_id = result.id;
                        topic(selected_id);
                    })
            }

            function update(){
                history.pushState({}, 'update', '/update');
                fetch('/topics/'+selected_id)
                .then(function(type){
                    return type.json();
                })
                .then(function(result){
                    document.querySelector('article').innerHTML = `
                    <form action="/topics/${selected_id}" method="PUT" onsubmit="updateSubmitHandler();">
                        <p><input type="text" value="${result.title}" name="title" placeholder="title"></p>
                        <p><input type="text" value="${result.body}" name="body" placeholder="body"></p>
                        <p><input type="submit"></p>
                    </form>
                `
                });
            }
            nav();
            control();
            var pathname = location.pathname;
            if(pathname === '/'){                
                welcome();
            } else if(pathname === '/create'){
                create();
            } else if(pathname === '/update'){
                update();
            } else {
                var match = location.pathname.match(/\/([0-9]+)/);
                var selected_id = match[1];
                topic();
            }
        </script>
    </body>
</html>

```