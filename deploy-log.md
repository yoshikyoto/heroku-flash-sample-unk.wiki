```
$ heroku container:push --app appname web
Heroku CLI submits usage information back to Heroku. If you would like to disable this, set `skip_analytics: true` in /Users/yoshiyuki_sakamoto/.config/heroku/config.json
=== Building web (/Users/yoshiyuki_sakamoto/python/mizutama-heroku/Dockerfile)
Sending build context to Docker daemon   12.8kB
Step 1/10 : FROM heroku/python
# Executing 3 build triggers...
Step 1/1 : ADD requirements.txt /app/user/
 ---> Using cache
Step 1/1 : RUN /app/.heroku/python/bin/pip install -r requirements.txt
 ---> Using cache
Step 1/1 : ADD . /app/user/
 ---> 741d69d1f1d3
Step 2/10 : RUN python --version
 ---> Running in 917817e7b2dc
Python 2.7.11
 ---> ca6a1f4dc248
Removing intermediate container 917817e7b2dc
Step 3/10 : RUN pwd
 ---> Running in ba8de6346c35
/app/user
 ---> 05796a58657f
Removing intermediate container ba8de6346c35
Step 4/10 : COPY ./app ./app
 ---> e7a6e1cc931d
Step 5/10 : RUN pwd
 ---> Running in a5e0cbf97d4b
/app/user
 ---> f9515661e8fe
Removing intermediate container a5e0cbf97d4b
Step 6/10 : RUN ls
 ---> Running in 75f01e10509f
Dockerfile
Dockerfile~
__init__.py
app
requirements.txt
 ---> b3cbc65c89a4
Removing intermediate container 75f01e10509f
Step 7/10 : WORKDIR ./app
 ---> 24ffd8801ea9
Removing intermediate container 5895c81fa307
Step 8/10 : RUN pwd
 ---> Running in 14cf5c5928bb
/app/user/app
 ---> 11ca50ea47ea
Removing intermediate container 14cf5c5928bb
Step 9/10 : RUN ls
 ---> Running in ad5ee733e0a0
__init__.py
__init__.pyc
app.py
app.pyc
app.py~
templates
 ---> 0b239453b257
Removing intermediate container ad5ee733e0a0
Step 10/10 : CMD gunicorn -b 0.0.0.0:$PORT app.app:app --log-file=-
 ---> Running in a4fc86fee467
 ---> b1d63131b937
Removing intermediate container a4fc86fee467
Successfully built b1d63131b937
Successfully tagged registry.heroku.com/mizutama/web:latest
=== Pushing web (/Users/yoshiyuki_sakamoto/python/mizutama-heroku/Dockerfile)
The push refers to a repository [registry.heroku.com/mizutama/web]
7d1e6eb2e2fd: Pushed
7a759a66dc25: Pushed
c52d3d5a0346: Layer already exists
5bb673ba2961: Layer already exists
8d0887494845: Layer already exists
73505885cf33: Layer already exists
4b8af2daf74f: Layer already exists
b81d5cd0e0a0: Layer already exists
f0a62f244ba4: Layer already exists
2fcbe1acab3c: Layer already exists
d7a43d924aad: Layer already exists
092412f5c79b: Layer already exists
7dcf9a56f319: Layer already exists
5f70bf18a086: Layer already exists
45befd8a8901: Layer already exists
latest: digest: sha256:18e8e3b7008e9899d7803acdb71ef6dc80a09e57035447c81fd90e9474d75124 size: 3449
```