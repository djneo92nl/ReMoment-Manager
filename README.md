# ReMoment Manager

Host service (plain Node 18+, no npm packages) that sits next to Docker and shows, restarts and upgrades the ReMoment server's compose project, manages SMB shares and NAS mounts. Listens on 127.0.0.1 by default.

Part of [ReMoment Server](https://github.com/djneo92nl/ReMoment-Server); its design and API are in that repo: `docs/architecture/manager.md` (comments here that mention `docs/...` mean that repo).

```bash
npm test                                   # node --test test/*.test.js
sudo install/install-linux.sh --project-dir /opt/remoment    # systemd service (see --help)
install/install-macos.sh --project-dir ~/Code/ReMomentServer # launchd user agent
```

`--project-dir` is the ReMoment Server checkout (the folder with `docker-compose.prod.yml` and `.env`); it defaults to the folder above this repo. The server's Ansible playbook `ansible/manager.yml` clones this repo and installs it.
