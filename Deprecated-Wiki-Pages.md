# Developing bokeh apps for QLF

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

***

# Deployment at ql.linea.gov.br


`ql.linea.gov.br` is the testing server for QLF at [LIneA](https://www.linea.gov.br). Follow these instructions to deploy a new QLF build. QLF builds are pushed to [`lineait` docker hub account](https://hub.docker.com/r/lineait/qlf/) on demand as new features are implemented.

1. Install Docker

This step was already done at `ql.linea.gov.br` server, but is documented here for completeness:

`ql.linea.gov.br` (webback5) runs CentOS 7, follow this installation steps to [install docker](https://www.digitalocean.com/community/tutorials/how-to-install-and-use-docker-on-centos-7). A sudo user is required.

After the installation add the `quicklook` user to the docker group.

```
sudo usermod -aG docker quicklook
```

2. Follow the README.md instructions if you need
to [create a new build for QLF](https://github.com/desihub/qlf/blob/master/README.md), otherwise go to step 3.

3. Run the docker image

Verify that docker is running:

```
sudo systemctl status docker
```

Change to `quicklook` user at `ql.linea.gov.br`

```
sudo su quicklook
```

and run the [latest docker image available](https://hub.docker.com/r/lineait/qlf/). Suppose  it is tagged `v0.5`, then

```  
docker run -it -p 5006:5006 -p 8000:8000 lineait/qlf:v0.5
```
 `docker` will pull the `lineait/qlf:v0.5` image from docker hub and deploy it. The application will run at:
   
``` 
http://ql.linea.gov.br:8000
```

To check the docker processes running use:

```
docker ps -a
```

***

# Data Ingestion (test data)

***

