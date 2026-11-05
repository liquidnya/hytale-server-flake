# Hytale Server Flake

## Current features

- Module for configuring Hytale servers
  - Service to automatically download server assets
  - Support for linking files from the store (such as plugins) into the server
    directory
  - Support for running the server in a tmux session

## Usage

- Add the following to your `flake.nix`:

  ```nix
  inputs.hytale-flake = {
    url = "github:liquidnya/hytale-server-flake";
    inputs.nixpkgs.follows = "nixpkgs";
  };
  ```

- Add the following to your system configuration and tweak to your needs:

  ```nix
  imports = [
    inputs.hytale-flake.nixosModules.hytale-servers
  ];

  services.hytale-servers = {
    enable = true;

    servers = {
      foobar = {
        autoUpdate = true;
        enable = true;
        listenAddress = "12.34.56.78";
        port = 5520;
        openFirewall = true;
        patchline = "release";
        # tmux.enable = true;

        mods = mods: with mods; [
          # https://github.com/ErdbeerbaerLP/HT-DiscordIntegration
          hytale-discord-integration
        ];

        files = {
          "mods/DiscordIntegration_DiscordIntegration/DiscordIntegration.json".source = ./DiscordIntegration.json;
        };
      };
    };
  };
  ```

For more options, see
[modules/hytale-servers.nix](./modules/hytale-servers.nix]).

Before starting the server, it's required to run `hytale-server-download` as the
service user (`hytale` by default) once in order to fetch the server jar and
assets. You won't need to run this again, as the server is able to update
itself; please refer to the official Hytale docs for details.

## Caveats

This project has the following known issues:

- Services will hang on first launch since credentials are required
- Server doesn't log to the journal when tmux is used
- Activation script takes a while to build

## Roadmap

- [ ] Add a project-specific CLI to list, start, stop, and attach the terminal
      to the server process. This will replace the tmux session feature.
- [x] Add selected open-source mods to this flake
  - [x] Add
        [Hytale Discord Integration mod by ErdbeerbaerLP](https://github.com/ErdbeerbaerLP/HT-DiscordIntegration)
- [ ] Make the downloader service not block or fail when the auth token isn't
      valid
- [ ] Improve the activation script
  - [ ] cleanup code
  - [ ] support setting permission flags

## Adding and Updating Hytale Server Mods

To add a hytale server mod to this repository please create a GitHub issue.

To update a hytale server mod:

1. Look at the available versions: <https://maven.hytale.com/release/com/hypixel/hytale/Server/maven-metadata.xml>

2. Pick a version and update [0001-Update-hytale-server.patch](packages/hytale-discord-integration/0001-Update-hytale-server.patch)

3. Run:

    ```bash
    # this will update packages/hytale-discord-integration/deps.json
    bash -c '$(nix build --print-out-paths --no-link .#hytale-discord-integration.mitmCache.updateScript)'
    ```

## Credits

This project originates from [essegd](https://github.com/essegd) and is largely
inspired by [nix-minecraft](https://github.com/Infinidoge/nix-minecraft), and
portions of the activation script are derived from
[home-manager](https://github.com/nix-community/home-manager). All 3 relevant
MIT licenses of this project can be found in [LICENSE.md](./LICENSE.md).

Note that the nix source code in this project is MIT licensed, but packages within this project can have different licenses (including unfree ones).
See the `meta.license` property of packages.
