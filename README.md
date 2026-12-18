# haos-management apps

Supervisor app repository for the HAOS host's PKI receiver. It holds metadata only:
`repository.yaml` and `pkiops_receiver/{config.yaml, README.md, CHANGELOG.md, DOCS.md}`.
The image is the private `ghcr.io/phroph/pkiops-receiver:<version>`; Supervisor pulls it with a
`read:packages` registry credential and never builds anything from this repository.

Owner: [phroph/haos-management](https://github.com/phroph/haos-management) (design
`docs/RECEIVER_APP_DESIGN.md` §6). Do not edit by hand. Each file under `pkiops_receiver/` is a
byte copy of the reviewed release in haos-management, written by `tools/publish_metadata.py`:

- a privilege-neutral release is published by haos-management's fleet-deploy module on Tidus;
- a privilege-changing release (any change to the config outside `name`, `version`,
  `description`, `url`, `stage` and `ports_description`) is published by the owner with
  `--privilege-change`.

The published `pkiops_receiver/config.yaml` decides the image and the privileges Supervisor grants on update, so this
repository is a privileged root of trust: reverting a metadata commit within 24 h of publication
stops an auto-update rollout.

Store URL: `https://github.com/phroph/haos-management-app`, installed slug `a66d0a03_pkiops_receiver`.
