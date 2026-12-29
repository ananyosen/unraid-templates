# Unraid templates

## Gitea-Runner-DinD

Template for the official [Gitea runner](https://gitea.com/gitea/runner), the successor to `act_runner`. It uses `gitea/runner:6-dind`, which runs jobs in its own Docker daemon instead of using Unraid's Docker socket. The container runs in **privileged** mode, so only run workflows you trust.

### Setup

1. Use Gitea 1.26.2 or newer with Actions enabled.
2. Get a registration token from `/admin/actions/runners` on your Gitea instance.
3. Install the template and fill in the Gitea URL (not `localhost`) and the token.
4. Set **Docker Storage** to a folder directly on an existing pool, such as `/mnt/cache/gitea-runner-docker`. Avoid `/mnt/user`. If the pool name is wrong, the data may end up in RAM.

The runner should then appear in Gitea's runner list.

### Changing settings

- **Labels:** edit Runner Labels and apply. This field overrides `runner.labels` in a config file, so remove the setting if you want to set labels there. Clearing it is not enough, because Unraid then uses the default again.
- **Gitea URL, token and name:** these are only used for the first registration. To change them, stop the container, delete `.runner` from the Runner Data folder, update the fields and start it again. This registers a new runner, so remove the old one in Gitea.
- **Other options:** create `config.yaml` in the Runner Data folder, then set Config File to `/data/config.yaml`. For example, to run two jobs at once:

  ```yaml
  runner:
    capacity: 2
  ```

  See the [full list of options](https://gitea.com/gitea/runner/src/branch/main/internal/pkg/config/config.example.yaml).

### Moving from `act_runner`

Install this as a new runner with its own data folder, then remove the old one. Variables such as `GITEA_RUNNER_CAPACITY` no longer work; use the config file.

### Updates

The template uses the `6-dind` tag, so Unraid offers new 6.x releases as normal container updates. It does not move to version 7 on its own. To change major version, read the [release notes](https://gitea.com/gitea/runner/releases), then edit the container and change the tag in **Repository**, for example to `gitea/runner:7-dind` once it exists.
