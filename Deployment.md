For production mode the app should be deployed to a WSGI server. See [Flask documentation](http://flask.pocoo.org/docs/1.0/deploying/) for more details.

What you essentially need to do, is to import the `app` object from the `Boa` module. Make sure your instance directory (`myconference`) is the current working directory during the Python import, otherwise it will fail to load the correct configuration.

Here is an example script for FCGI. It requires the Python package `flup6` (Python3) or `flup` (Python2).

```python
#!/usr/bin/env python3.6

import os
import sys
sys.path.insert(0, os.path.join(os.environ['HOME'], 'Boa'))
os.chdir(os.path.join(os.environ['HOME'], 'myconference'))

from Boa import app
from flup.server.fcgi import WSGIServer

class ScriptNameStripper(object):
   def __init__(self, app):
       self.app = app

   def __call__(self, environ, start_response):
       environ['SCRIPT_NAME'] = '/myconference'
       return self.app(environ, start_response)

app = ScriptNameStripper(app)

if __name__ == '__main__':
    WSGIServer(app).run()
```