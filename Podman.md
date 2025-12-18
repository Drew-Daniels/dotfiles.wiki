# Podman

## MacOS

Initial setup: https://podman.io/docs/installation#macos

```bash
podman machine init
podman machine start
podman info
```

## Rootless Configuration

Follow the Podman documentation steps [here](https://github.com/containers/podman/blob/905721cae54adb755605a545fb2c6a5dd6404b1a/docs/tutorials/rootless_tutorial.md#etcsubuid-and-etcsubgid-configuration) to set up rootless

Most likely, will run:

```bash
sudo usermod --add-subuids 100000-165535 --add-subgids 100000-165535 drew
```
