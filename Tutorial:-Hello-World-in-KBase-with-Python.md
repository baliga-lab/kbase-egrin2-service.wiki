This is a step-by-step tutorial for creating a minimal Flask-based KBase service without dependencies on other KBase modules, so to say the "Hello world" of KBase modules with Python. Install flask and its dependencies on your instance and write a small `service.py`:

```python
#!/usr/bin/env python
from flask import Flask, Response
import json

app = Flask(__name__)

@app.route('/')
def index():
    return Response(json.dumps({'msg': 'Hello world'}),
                    mimetype='application/json')

if __name__ == '__main__':
    app.run(host='0.0.0.0', port=8080)
```
