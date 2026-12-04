---
title: "fastapi Hello world"
tags:
  - FastAPI
  - python
---

참고 링크: https://github.com/OKEunsu/fastapi-project-study/commit/180e9333fedef6d76eb466c0887089c44447ce07

appserver - app.py

```python
from fastapi import FastAPI

app = FastAPI()
```

```python
fastapi dev appserver/app.py
```

```
FastAPI   Starting development server 🚀
         Searching for package file structure from directories with __init__.py files
         Importing from C:\\Users\\WD\\Desktop\\fastapi-project-study

module   📁 appserver
         ├── 🐍 __init__.py
         └── 🐍 app.py

  code   Importing the FastAPI app object from the module with the following code:

         from appserver.app import app

   app   Using import string: appserver.app:app

server   Server started at <http://127.0.0.1:8000>
server   Documentation at <http://127.0.0.1:8000/docs>

   tip   Running in development mode, for production use: fastapi run

         Logs:

  INFO   Will watch for changes in these directories: ['C:\\\\Users\\\\WD\\\\Desktop\\\\fastapi-project-study']
  INFO   Uvicorn running on <http://127.0.0.1:8000> (Press CTRL+C to quit)
  INFO   Started reloader process [25028] using WatchFiles
  INFO   Started server process [26032]
  INFO   Waiting for application startup.
  INFO   Application startup complete.

```

127.0.0.1:8000 접속

![](<attachments/fastapi-hello-world-image.png>)

127.0.0.1:8000:docs 접속

![](<attachments/fastapi-hello-world-image-1.png>)

```python
from fastapi import FastAPI

app = FastAPI()

@app.get("/")
def hello_world() -> dict:
    return {"message": "Hello World"}
```

![](<attachments/fastapi-hello-world-image-2.png>)