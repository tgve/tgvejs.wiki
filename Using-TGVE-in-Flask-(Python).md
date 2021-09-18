Doc In Progress (DIP)

This may sound obvious to experts but I am sure there are people out there who might ask whether it is possible to use the front-end (npm package) in a Flas app?

## What is Flask?

Flask is a Python based web application "micro" framework and R's `plumber` is inspired by it. From the v2 [docs](https://flask.palletsprojects.com/en/2.0.x/foreword/):

> “Micro” does not mean that your whole web application has to fit into a single Python file (although it certainly can), nor does it mean that Flask is lacking in functionality.

So TGVE must also be able to run within a flask app. 

## Using the template repository (Create React App)

Please refer to the TGVE docs or Create React App to build the template repository where you have a `build` folder that includes `index.html` and the full application. What we are going to do is simply get this to be served by Flask. In the next section we will see how we can pass variables to TGVE from Python. You also need to be familiar with working with Flask but we take that as given as you are reading this entry. For now [this](https://stackoverflow.com/a/45634550) simple Python script slightly modified should be enough:

```python
# tgve.py
import os
from flask import Flask, send_from_directory

app = Flask(__name__, static_folder='path_to_template_repo/build/') # find that trailing slash needed

# Serve React App
@app.route('/', defaults={'path': ''})
@app.route('/<path:path>')
def serve(path):
    if path != "" and os.path.exists(app.static_folder + '/' + path):
        return send_from_directory(app.static_folder, path)
    else:
        return send_from_directory(app.static_folder, 'index.html')


if __name__ == '__main__':
    app.run(use_reloader=True, port=5000, threaded=True)
```
Quick explanation of the Python script is that first route ("/") serves what is inside the `static_folder` path. The second route (`/<path:path>`) checks the provided path against the static folder, if it exists it would serve it (such as a js file in our case) if not it would fallback to static folder's `index.html` file.
 
We just need to run `python tgve.py` assuming you saved the script in `tgve.py` file and you have your environment setup for Python. You should see something like this (notice the famous Flask port 5000):
<img src="https://user-images.githubusercontent.com/408568/133886684-e9266d1b-79ab-43e5-8606-84dc8b26da2a.png" width="100%" />

## Serving data to TGVE


TODO: add full docs + code in.