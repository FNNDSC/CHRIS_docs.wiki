# ChRIS based on the new Flask pfcon

## Abstract

This page provides instructions to instantiate and test the new ChRIS that uses the new Flask-based pfcon

### Instantiate the new ChRIS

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

### Add an additional remote environment with an interactive pfcon on another terminal for deeper testing

1. Build local dev pfcon

```bash
cd pfcon
git checkout flask
docker build -t local/pfcon:dev -f Dockerfile_dev .
```
2. Modify ``pfcon/docker-compose_dev.yml`` to use ``local/pfcon:dev``

3. Run interactive pfcon

```bash
cd pfcon
mkdir -p FS/remote
export STOREBASE=$(pwd)/FS/remote
docker-compose -f docker-compose_dev.yml run --service-ports pfcon_service
```

4. Add the new ``pfcon-pfioh-pman`` instances as a remote environment

    * Log in to CUBE's admin site http://localhost:8000/chris-admin/
    * Add a new compute resource with ``Compute url:`` ``http://<your_machine_ip_addr>:5006``
    * Register your testing plugins with the new compute resource

