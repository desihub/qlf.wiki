Example docker-compose.yml deployment file:

```
version: '2'
services:
  app:
    image: registry.spin.nersc.gov/felipelm/qlf_backend:1.4
    user: 75605:58102
    environment:
      - LOGS_DIRECTORY=False
      - QLF_API_URL=http://localhost:8000/dashboard/api
      - QLF_BASE_URL=http://localhost:8000
      - QLF_HOSTNAME=*
      - QLF_PORT=8000
      - EMAIL_USE_TLS = False
      - EMAIL_HOST=localhost
      - EMAIL_PORT=25
      - EMAIL_HELPDESK=LIneA Science Server <helpdesk@linea.gov.br>
      - UPDATE_DEPENDENCIES=False # run conda and pip install when starting container
      - RUN_DB_MIGRATIONS=False
      - POSTGRES_PASSWORD_FILE=/run/secrets/qlf-db-pw
      - POSTGRES_USER=quicklook
      - POSTGRES_DB=desi_dev
      - POSTGRES_PORT=60042
      - POSTGRES_OPTIONS=-c search_path=qlf
      - DB_NAME=db.replicator.dev-cattle.stable.spin.nersc.org
      - PIPELINE_ARMS=b # e.g. b,r,z
      - PIPELINE_SPECTROGRAPHS=0 # e.g. 0,1,2,3,4,5,6,7,8,9
      - PIPELINE_LOGLEVEL=INFO # e.g. DEBUG, INFO, WARNING or ERROR
      - PIPELINE_MAX_WORKERS=0 # maximum workers running at the same time (0 for unlimited)
      - PIPELINE_DELAY=20
    working_dir: /app/
    ports:
      - "60050:8000"
    command: ./run.sh # script that runs on docker-compose up
    cap_drop:
      - ALL
    secrets:
    - mode: '0444'
      uid: '75605'
      gid: '75605'
      source: db.qlf.qlf_db_pw 
      target: qlf-db-pw
  web:
    image: registry.spin.nersc.gov/felipelm/nginx:1.5
    ports:
      - "60049:8080"
    user: 75605:58102
    group_add:
    - nginx
    cap_drop:
    - ALL

secrets:
  db.qlf.qlf_db_pw:
    external: true
```