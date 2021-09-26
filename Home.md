# Welcome to MediaDC Wiki

Nextcloud Media Duplicate Collector application

**📸📹 Collect photo and video duplicates to save your cloud storage space**

## Why is this so awesome?

* **:recycle: Detects similar and duplicate photos/videos with different resolutions, sizes and formats**
* **:watch: Schedule duplicates collection**
* **:bulb: Easily saves your cloud storage space and time for sorting**

<img src="https://raw.githubusercontent.com/andrey18106/mediadc/main/screenshots/task-managment.png" alt="mediadc-task" width="1024"/>
<img src="https://raw.githubusercontent.com/andrey18106/mediadc/main/screenshots/admin-config.png" alt="mediadc-config" width="1024"/>

## [Install Requirements](#installation)

To install MediaDC application just download and enable it from Nextcloud Apps store. After that you need to press **install** button for auto install python module dependencies on _Configuration_ page, that appears on first installation (only for administrator). On some systems, additional steps are needed. Look at [**Auto Install FAQ**](Auto-Install-FAQ).
| Name      | Version  |
|-----------|----------|
| PHP       | ^7.4     |
| Python    | ^3.6.8   |
| Nextcloud | ^21      |

<img src="https://raw.githubusercontent.com/andrey18106/mediadc/main/screenshots/install-view.png" alt="mediadc-installed" width="1024"/>

---

## [Usage](#usage)

On the Tasks page you can see the form for creating a new Collector Task.
If task successfully created you will see an appropriate notification and a new task in the list next to the form.

| # | Need       | Description                                                                                 |
| - | ---------- | ------------------------------------------------------------------------------------------- |
| 1 | required   | Choose target directories (where to search duplicates)                                      |
| 2 | optional   | Choose directories to exclude (which shouldn't be scanned)                                  |
| 3 | optional   | Choose custom exclude mask (if excluding certain directories doesn't fit your requirements) |
| 4 | optional   | Choose target mime type (photo [default], video, or photo and video)                        |
| 5 | optional   | Choose similarity threshold (if default doesn't fit your requirements)                      |

After task finished (appropriate status will indicate it) you can see the results of scanning, delete found duplicates, remove group without deleting their files (if the result not satisfies you), restart task with previous settings, edit task and restart, and finally delete the task if it not needed any more.

---


## [Links](#links)

**Frequently asked questions:** [**FAQ**](FAQ)

**For install python dependencies with hands visit:** [**Manual Install**](Manual-install)

**To read more about python requirements part and understand what happens install process:** [**Install Overview**](Install-Overview)

**If your problem is not listed in any previous links, please report it:** [**Report Issue**](https://github.com/andrey18106/mediadc/issues/new)

**To read more about what to expect next and future ideas for project, visit:** [**Whats next**](https://github.com/andrey18106/mediadc/wiki/Whats-next)

_We always happy to hear about new ideas, proposals and pull requests._

---


## [Changelog](#changelog)

> Version 0.1.1 (26 September 2021)

* Fixed description, changelog, screenshots.

* Fixed not working Viewer of image/video on Nextcloud 22 version.



> Version 0.1.0 (24 September 2021)

* First release.