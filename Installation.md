To install the MediaDC application download and enable it from the Nextcloud Apps store. After that, you need to press the **install** button for auto-install python module dependencies on the _Configuration_ page, that appears on the first installation (only for administrators).

On some systems, additional steps are needed, they are described here: [Auto Install FAQ](https://github.com/andrey18106/mediadc/wiki/Auto-Install-FAQ). If you are using Nextcloud Alpine Docker - check out [mediadc docker example](https://github.com/andrey18106/mediadc-docker-example) configuration.

Also, there is a [Docker Mod](https://github.com/linuxserver/docker-mods/tree/nextcloud-mediadc) for [linuxserver/docker-nextcloud](https://github.com/linuxserver/docker-nextcloud) that installing all dependencies for MediaDC.
It can be used simply by adding the following environment variable to the docker run command/docker-compose file: `DOCKER_MODS=linuxserver/mods:nextcloud-mediadc` (thanks to [JonathanTreffler](https://github.com/andrey18106/mediadc/issues/56)).

## Requirements:
| Name      | Version  |
|-----------|----------|
| OS        | 64bit   |
| PHP       | ^7.3     |
| Python    | ^3.6.8   |
| Nextcloud | ^21      |
| Database  | MySQL, MariaDB, PostgreSQL |


<img src="https://raw.githubusercontent.com/andrey18106/mediadc/main/screenshots/mediadc_configuration.png" alt="mediadc-installed" width="1024"/>
