### Create a base project

```sh
# Decide on the project name
MY_PROJECT_NAME=hello_poncho

# Create and initialize a project directory
mkdir $MY_PROJECT_NAME && cd $MY_PROJECT_NAME

# Create a README.md file
echo "The content of this file is adopted from [nerves-project/nerves_examples](https://github.com/nerves-project/nerves_examples/tree/main/hello_phoenix).\n\n$(curl -L https://raw.githubusercontent.com/nerves-project/nerves_examples/main/hello_phoenix/README.md)" > README.md

# Initialize git
git init && git add -A && git commit -m "Make a project dir"

# Specify erlang and elixir versions
asdf local erlang 23.3.1
asdf local elixir 1.12.0-otp-23

# Create a Nerves firmware Mix project
mix archive.install hex phx_new
mix nerves.new "$MY_PROJECT_NAME"_firmware
git add -A && git commit -m "Initialize a firmware mix project"

# Create a Phoenix LiveView UI Mix project
mix phx.new "$MY_PROJECT_NAME"_ui --no-ecto --live
git add -A && git commit -m "Initialize a UI mix project"
```

### Add to the Firmware the UI as a dependency

```elixir
# hello_poncho_firmware/mix.exs

{:hello_poncho_ui, path: "../hello_poncho_ui", targets: @all_targets, env: Mix.env()},
```

### Set up WIFI in the Firmware app

```elixir
# hello_poncho_firmware/config/target.exs

{"wlan0",
  %{
    type: VintageNetWiFi,
    vintage_net_wifi: %{
      networks: [
        %{
          key_mgmt: :wpa_psk,
          ssid: System.get_env("NERVES_NETWORK_SSID"),
          psk: System.get_env("NERVES_NETWORK_PSK")
        }
      ]
    },
    ipv4: %{method: :dhcp}
  }}
```

### Tweak config for Phoenix

```elixir
# hello_poncho_firmware/config/config.exs

import_config "../../hello_poncho_ui/config/config.exs"

config :hello_poncho_ui, HelloPonchoUiWeb.Endpoint,
  # Nerves root filesystem is read-only, so disable the code reloader
  code_reloader: false,
  http: [port: 80],
  # Use compile-time Mix config instead of runtime environment variables
  load_from_system_env: false,
  # Start the server since we're running in a release instead of through `mix`
  server: true,
  url: [host: "nerves.local", port: 80]
```

### Build the firmware

Follow the instructions in [Nerves official Hello Phoenix example](https://github.com/nerves-project/nerves_examples/tree/main/hello_phoenix#how-to-use-this-repository).

## Resources

- [Poncho Projects](https://embedded-elixir.com/post/2017-05-19-poncho-projects/)
- [Nerves Phoenix Web interfaces](https://hexdocs.pm/nerves/user-interfaces.html#phoenix-web-interfaces)
- [nerves_examples/hello_phoenix](https://github.com/nerves-project/nerves_examples/tree/main/hello_phoenix)
