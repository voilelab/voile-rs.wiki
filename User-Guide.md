## Run

Voile offers a straightforward setup process. Simply running the binary will automatically handle the default configuration.

By default, it will use the default folder depending on your operating system:

* Linux: `$HOME/.config/Voile/`
* Windows: `%APPDATA%\Voile\`
* macOS: `$HOME/Library/Application Support/Voile/`

## Config Directory

To start the program with a specific path to the configuration folder, you can run the following command:

```bash
./app [config_dir]
```

Replace `[config_dir]` with the desired path to the folder containing the configuration files. This allows you to override the default settings directory and specify a custom location for the configuration files.

## Default Login

Upon initiating the application, the initial step is to log in. The default password for the login is set to `admin`.
However, it is strongly recommended to change the default password, especially if the application is exposed to the public, to enhance security measures.


