### How to use
1. Change `backend/docker-compose.yml` environment variable `BOKEH_TEST` to `true`;
2. Start qlf normally with `./start.sh`
3. Run `docker exec -it backend_qlf_1 ./startBokeh.sh` to start bokeh
4. To stop use `ctrl+c`