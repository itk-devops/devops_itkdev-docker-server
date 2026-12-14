# Docker compose server

Simple wrapper around `docker compose`.

> [!WARNING]
> ## Needs refactor
> We depend on the archived and unmaintained [pkg](https://www.npmjs.com/package/pkg). Pkg recommends Node.js 21’s 
> support for [single executable applications](https://nodejs.org/api/single-executable-applications.html) as an 
> possible alternative.

## Usage

The tool is installed on the ITK docker servers as `itkdev-docker-compose-server`. The alias `idc` points to it.
The Ansible playbook `services/docker/itkdev-docker-compose-server.yml` in `devops_server_setup` installs it.
The playbook downloads the binary from the GitHub release to `/usr/local/bin/itkdev-docker-compose-server`.
It also installs the bash completion file `completion/itkdev-docker-server-completion.bash`.

Run the tool in the site directory. All arguments go to `docker compose`.

``` shell
idc pull
idc up --detach
idc --base /data/www/<site>/htdocs ps
```

The tool runs `docker compose --env-file <env-file> --file <file> ...` in the base directory.

The diagram shows what the tool does when you run a command.

```mermaid
flowchart TD
    A["idc args"] --> B{"Env file exists in base?"}
    B -- no --> C["Print error. Exit 1"]
    B -- yes --> D["Remove tool options from args"]
    D --> E{"--dump-info?"}
    E -- yes --> F["Read compose files. Print JSON"]
    E -- no --> G["Read COMPOSE_FILES from env file"]
    G --> H{"--debug?"}
    H -- yes --> I["Print the docker compose command"]
    H -- no --> J["Run docker compose in base"]
    J --> K["Return the docker compose exit code"]
```

### Options

| Option        | Default                | Description                                                |
|---------------|------------------------|------------------------------------------------------------|
| `--env-file`  | `.env.docker.local`    | Environment file in the base directory. It must exist.     |
| `--base`      | `.`                    | Directory with the environment file. Compose runs here.    |
| `--docker`    | `/usr/bin/docker`      | Path to the docker executable.                             |
| `--debug`     | `false`                | Print the `docker compose` command. Do not run it.         |
| `--dump-info` | `false`                | Print the images, versions and ports of the services as JSON. |

The tool removes these options from the arguments. It passes all other arguments to `docker compose`.
The tool returns the exit code of `docker compose`.

### Environment file

The environment file can set `COMPOSE_FILES`. This is a comma-separated list of compose files.
The default value is `docker-compose.server.yml`.

## Release

A push of a tag in the format `*.*.*` starts the workflow `.github/workflows/build_release.yml`.
The workflow runs `npm run build` in a `node:18` container.
It creates a GitHub release with the `itkdev-docker-compose-server` binary (linux-x64) and `checksum.txt`.

The diagram shows the path from a tag to the installed binary.

```mermaid
flowchart LR
    A["Push tag *.*.*"] --> B["build_release.yml: npm run build"]
    B --> C["GitHub release: binary and checksum.txt"]
    C --> D["devops_server_setup playbook"]
    D --> E["/usr/local/bin/itkdev-docker-compose-server"]
```

## Development

``` shell
task dev:install
task dev:build
```

Run `task dev:build --force` to force a rebuild of the `itkdev-docker-compose-server` binary.
