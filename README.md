# YoungShell ⚡

YoungShell is a lightweight CLI reverse shell payload generator with an integrated TCP listener. Run `ruby youngshell.rb --help` to view all available options.

## Interface

```text

  __      __                                        _____    __                  __  __
 /$$     /$$                                       /$$$$$$  /$$                 /$$ /$$
|  $$   /$$/                                      /$$__  $$| $$                | $$| $$
 \  $$ /$$//$$$$$$  /$$   /$$ /$$$$$$$   /$$$$$$ | $$  \__/| $$$$$$$   /$$$$$$ | $$| $$
  \  $$$$//$$__  $$| $$  | $$| $$__  $$ /$$__  $$|  $$$$$$ | $$__  $$ /$$__  $$| $$| $$
   \  $$/| $$  \ $$| $$  | $$| $$  \ $$| $$  \ $$ \____  $$| $$  \ $$| $$$$$$$$| $$| $$
    | $$ | $$  | $$| $$  | $$| $$  | $$| $$  | $$ /$$  \ $$| $$  | $$| $$_____/| $$| $$
    | $$ |  $$$$$$/|  $$$$$$/| $$  | $$|  $$$$$$$|  $$$$$$/| $$  | $$|  $$$$$$$| $$| $$
    |__/  \______/  \______/ |__/  |__/ \____  $$ \______/ |__/  |__/ \_______/|__/|__/     v1.0
                                        /$$  \ $$
                                       |  $$$$$$/
                                        \______/   A fast and comprehensive reverse shell payload generator.
                                        
Usage: ruby youngshell.rb [options]
    -i, --ip IP                      Attacker IP address
    -P, --port PORT                  Port to listen on
    -p, --platform PLAT              Platform to use (default: python)
    -o, --output DIR                 Output directory
    -l, --listen                     Generate file and start listener
        --list                       List platforms
    -h, --help                       Help

```

## Install

Requirements:
- Ruby 3.x
- Git
- Internet access

```bash
git clone https://github.com/iblamemateus/youngshell.git
cd youngshell
ruby youngshell.rb --help
```

## Screenshot
![screenshot](https://github.com/iblamemateus/youngshell/blob/main/example.png)

## Disclaimer

The author is not responsible for any misuse of this tool. You are solely responsible for your actions and any resulting consequences.
