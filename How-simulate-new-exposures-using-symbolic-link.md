#### 1. Add a volume in the docker-compose.yml pointing to the directory containing the exposures / nights:

```vi docker-compose.yml```

```
volumes:
    - ./frontend/:/home/node
    - ./ql_mapping:/home/node/src/assets/ql_mapping
    - /home/singulani/data:/home/singulani/data
```


#### 2. Start QLF

./start.sh


#### 3. Create a symbolic link within the DESI_SPECTRO_DATA directory with the following steps:

```
cd backend/spectro/data/20191017/
mkdir 00003910
cd 00003910
# it is recommended to create the first fibermap
ln -s /home/singulani/data/20191017/00003910/fibermap-00003910.fits . 
ln -s /home/singulani/data/20191017/00003910/desi-00003910.fits.fz .
```


#### 4. Start monitor

*** _It is worth remembering that the ICS simulation always gets the last exposure in ascending order of directories (nights and exposures)._