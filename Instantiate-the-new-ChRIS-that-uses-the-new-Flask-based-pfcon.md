# ChRIS based on the new Flask pfcon

## Abstract

This page provides instructions to instantiate and test the new ChRIS that uses the new Flask-based pfcon

1. Build local pfcon

```bash
git clone https://github.com/FNNDSC/pfcon.git
cd pfcon
git checkout flask
docker build -t local/pfcon .
```

2. Build local CUBE

```bash
git clone https://github.com/FNNDSC/ChRIS_ultron_backEnd.git
cd ChRIS_ultron_backEnd
git checkout pfcon_flask
docker build -t local/chris:dev -f Dockerfile_dev .
```

3. Run CUBE
In ``docker-compose_dev.yml`` change ``CHRISREPO`` and ``PFCONREPO`` to ``local``

```bash
cd ChRIS_ultron_backEnd
./make.sh
```