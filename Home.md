# Welcome to MediaDC Wiki

Nextcloud Media Duplicate Collector application

**📸📹 Collect photo and video duplicates to save your cloud storage space**

| Requires **[cloud_py_api](https://apps.nextcloud.com/apps/cloud_py_api)** and **[viewer](https://github.com/nextcloud/viewer)** apps

### MediaDC 0.3.0+ important notice

Since MediaDC 0.3.0 version **[cloud_py_api](https://apps.nextcloud.com/apps/cloud_py_api)** required to be installed and enabled first.
The same way for updates `cloud_py_api` should be updated first, then update MediaDC.
With MediaDC 0.3.0 version Configaration page removed and added pre-compiled Python binaries (with no need of python installations), which being downloaded on app enable/update.
But manual Python packages installation and usage of sources is kept, to use it follow next steps:
1. Change to `nextcloud/apps/mediadc` directory
2. Install required python packages from `requirements.txt` file: `python3 -m pip install -r requirements.txt`
3. In MediaDC Admin settings uncheck (disable) option `Use pre-compilbed Python binaries`

Tasks run logs located in mediadc appdata folder (`/path/to/nextcloud/data/appdata_ncinstanceid/mediadc/logs`).

| **Not working on FreeBSD systems for now**

## Why is this so awesome?

* **:recycle: Detects similar and duplicate photos/videos with different resolutions, sizes and formats**
* **:watch: Schedule duplicates collection**
* **:bulb: Easily saves your cloud storage space and time for sorting**

<img src="https://raw.githubusercontent.com/andrey18106/mediadc/main/screenshots/mediadc_home.png" alt="mediadc_home" width="1024"/>
<img src="https://github.com/andrey18106/mediadc/blob/v0.2.0/screenshots/mediadc_configuration.png" alt="mediadc_configuration" width="1024"/>

---


## [Links](#links)

**How to install:** [**Installation**](https://github.com/andrey18106/mediadc/wiki/Installation)

**How to use:** [**Usage**](https://github.com/andrey18106/mediadc/wiki/Usage)

**Frequently asked questions:** [**FAQ**](FAQ)

**For install python dependencies with hands visit:** [**Manual Install**](Manual-install)

**To read more about python requirements part and understand what happens install process:** [**Install Overview**](Install-Overview)

**If your problem is not listed in any previous links, please report it:** [**Report Issue**](https://github.com/andrey18106/mediadc/issues/new)

**To read more about what to expect next and future ideas for project, visit:** [**Whats next**](https://github.com/andrey18106/mediadc/wiki/Whats-next)

_We always happy to hear about new ideas, proposals and pull requests._

---

*Based on [ImageHash](https://github.com/JohannesBuchner/imagehash/) code with modifications.

*Tech details about how media hashes works can be found [here](https://content-blockchain.org/research/testing-different-image-hash-functions/) and [here](https://tech.okcupid.com/evaluating-perceptual-image-hashes-at-okcupid-e98a3e74aa3a)

---