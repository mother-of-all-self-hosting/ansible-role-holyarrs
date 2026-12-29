<!--
SPDX-FileCopyrightText: 2020 Aaron Raimist
SPDX-FileCopyrightText: 2020 Chris van Dijk
SPDX-FileCopyrightText: 2020 Dominik Zajac
SPDX-FileCopyrightText: 2020 Mickaël Cornière
SPDX-FileCopyrightText: 2020-2024 MDAD project contributors
SPDX-FileCopyrightText: 2020-2024 Slavi Pantaleev
SPDX-FileCopyrightText: 2022 François Darveau
SPDX-FileCopyrightText: 2022 Julian Foad
SPDX-FileCopyrightText: 2022 Warren Bailey
SPDX-FileCopyrightText: 2023 Antonis Christofides
SPDX-FileCopyrightText: 2023 Felix Stupp
SPDX-FileCopyrightText: 2023 Julian-Samuel Gebühr
SPDX-FileCopyrightText: 2023 Pierre 'McFly' Marty
SPDX-FileCopyrightText: 2024 Thomas Miceli
SPDX-FileCopyrightText: 2024-2026 Suguru Hirahara
SPDX-FileCopyrightText: 2026 spatterlight

SPDX-License-Identifier: AGPL-3.0-or-later
-->

# Setting up HolyArrs

This is an [Ansible](https://www.ansible.com/) role which installs [HolyArrs](https://holyarrs.com/) to run as a [Docker](https://www.docker.com/) container wrapped in a systemd service.

HolyArrs is a single app for shows, movies, music and downloads, which takes the place of Sonarr, Radarr, Lidarr, Bazarr, Prowlarr and Seerr. It finds titles, sends them to your download client, organizes the finished files into your library and lets others request what to add.

See the project's [documentation](https://docs.holyarrs.com/) to learn what HolyArrs does and why it might be useful to you.

## Adjusting the playbook configuration

To enable HolyArrs with this role, add the following configuration to your `vars.yml` file.

**Note**: the path should be something like `inventory/host_vars/mash.example.com/vars.yml` if you use the [MASH Ansible playbook](https://github.com/mother-of-all-self-hosting/mash-playbook).

```yaml
########################################################################
#                                                                      #
# holyarrs                                                             #
#                                                                      #
########################################################################

holyarrs_enabled: true

########################################################################
#                                                                      #
# /holyarrs                                                            #
#                                                                      #
########################################################################
```

### Set the hostname

To enable HolyArrs you need to set the hostname as well. To do so, add the following configuration to your `vars.yml` file. Make sure to replace `example.com` with your own value.

```yaml
holyarrs_hostname: "example.com"
```

After adjusting the hostname, make sure to adjust your DNS records to point the domain to your server.

>[!NOTE]
> The `holyarrs_path_prefix` variable can be adjusted to host under a subpath (e.g. `holyarrs_path_prefix: /holyarrs`).


### Set administrator's account details

You also need to specify administrator's account details by adding the following configuration to your `vars.yml` file:

```yaml
holyarrs_environment_variables_holyarrs_auth_initialusername: ADMIN_USERNAME_HERE
holyarrs_environment_variables_holyarrs_auth_initialpassword: ADMIN_PASSWORD_HERE
```

Generating a strong password (e.g. `pwgen -s 64 1`) is recommended for `holyarrs_environment_variables_holyarrs_auth_initialpassword`.

>[!NOTE]
> Subsequent changes to them will not affect the existing user.

### Mounting additional data directories (optional)

To give HolyArrs access to your media library and downloads, add the following configuration to your `vars.yml` file (adapt to your needs):

```yaml
holyarrs_container_additional_volumes_custom:
  - type: bind
    src: /path/on/the/host
    dst: /data
```

Keep the media library and the download client's directory inside this one directory, so that HolyArrs can import downloads with hardlinks instead of copies. The service runs as `holyarrs_uid`/`holyarrs_gid`, which needs write access to it.


### Extending the configuration

There are some additional things you may wish to configure about the service.

Take a look at:

- [`defaults/main.yml`](../defaults/main.yml) for some variables that you can customize via your `vars.yml` file. You can override settings (even those that don't have dedicated playbook variables) using the `holyarrs_environment_variables_additional_variables` variable

## Installing

After configuring the playbook, run the installation command of your playbook as below:

```sh
ansible-playbook -i inventory/hosts setup.yml --tags=setup-all,start
```

If you use the MASH playbook, the shortcut commands with the [`just` program](https://github.com/mother-of-all-self-hosting/mash-playbook/blob/main/docs/just.md) are also available: `just install-all` or `just setup-all`

## Usage

After running the command for installation, HolyArrs becomes available at the specified hostname like `https://example.com`.

## Troubleshooting

### Check the service's logs

You can find the logs in [systemd-journald](https://www.freedesktop.org/software/systemd/man/systemd-journald.service.html) by logging in to the server with SSH and running `journalctl -fu holyarrs` (or how you/your playbook named the service, e.g. `mash-holyarrs`).
