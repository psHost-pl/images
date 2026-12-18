# images

Docker images for psHost's Pterodactyl eggs, `ghcr.io/pshost-pl/images:<tag>`, linux/amd64:

- `nodejs_20`, `nodejs_22` to `nodejs_26`, from Pelican's egg images
- `java_8`, `java_11`, `java_16` to `java_19`, `java_21` to `java_25`, from Pterodactyl's egg images
- `java_26`, `java_27`, from Pelican's egg images (`java-pelican/`)

Both upstreams are MIT (`LICENSE.md`). Every 6 hours an image is rebuilt when its base image has changed; every Monday all are rebuilt for OS package updates.
