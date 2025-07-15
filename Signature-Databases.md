Signature databases are serialized Guava BloomFilter object format. Hypatia uses these databases to detect malware in your Android device. After installing the Hypatia the first thing you should is Updating databases with **Update databases** button in menu. You can either use default database server or override both server/signing key with the options in menu. Here are the servers that you can use:

### Signature Database Servers
| Database Link | Signing Key | Maintainer | Source | Extra Info |
| --- | --- | --- | --- | --- |
| [`https://maintainteam.codeberg.page/HypatiaDatabases/`](https://codeberg.org/MaintainTeam/HypatiaDatabases/)  | `5298C0C0C3E73288` | MaintainTeam | [Codeberg CI](https://codeberg.org/MaintainTeam/HypatiaDatabases/) | _default database_ `*`|
| [`https://maintainteam.github.io/HypatiaDatabases/`](https://codeberg.org/MaintainTeam/HypatiaDatabases/)  | `5298C0C0C3E73288` | MaintainTeam | [GitHub CI](https://github.com/MaintainTeam/HypatiaDatabases/) | `*` |
| [`https://lav.axpos.org/db`](https://lav.axpos.org/db) | `14C17E7F99EABF3F` | [@steadfasterX](https://github.com/steadfasterX) | [Ansible](https://github.com/sfX-android/automation_scripts/blob/ansible/roles/lovelacedb/tasks/main.yml) | part of [LoveLaceAV](https://codeberg.org/AXP-OS/packages_apps_LoveLaceAV/)

`*` <sub> Database updates occurs in per 2 day about midnight in both provider to `unsigned` branch. Then signing process made by [self-hosted CI](https://github.com/MaintainTeam/Hypatia/wiki/Self%E2%80%90Hosted-Signer-CI) and providers generates a static web-server</sub>