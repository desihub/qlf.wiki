Assuming you have followed the [QLF installation instructions](https://github.com/desihub/qlf/blob/master/README.md) 

1. Make sure you activate the quicklook environment

```
source ~/miniconda3/bin/activate quicklook
export QLF_ROOT=$HOME/quicklook
```

2. Start QLF

```
cd $QLF_ROOT/qlf/qlf
./run.sh
```

At this point you should have a database populated with data to feed the apps.

3. Run another instance of the bokeh server (using, for instance, port 5007)

```
export PYTHONPATH=$PYTHONPATH:.

bokeh serve --port 5007 dashboard/bokeh/<name of the app>/main.py
```

4. Open the app in your browser at http://localhost:5007

5. Make changes in the code 

Edit the file at `dashboard/bokeh/<name of the app>/main.py`

6. Restart the bokeh server

```
Ctrl+c
bokeh serve --port 5007 dashboard/bokeh/<name of the app>/main.py
```

7. See the changes in the browser at  http://localhost:5007

8. Have fun!