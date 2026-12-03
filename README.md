# xampp-linux-starter

Start XAMPP (LAMPP) on Linux with one command.

If you've installed XAMPP on Ubuntu, Pop!_OS, Mint or Debian, you've probably seen this:

```
XAMPP: Another web server is already running.
```

or Apache in XAMPP just won't start. That happens because the system's own Apache (`apache2`) is already using port 80. This script stops it, starts XAMPP, and opens phpMyAdmin in your browser.

## What it does

1. Stops the system `apache2` service if it's running
2. Runs `sudo /opt/lampp/lampp start`
3. Opens `http://localhost/phpmyadmin` in your default browser

If XAMPP fails to start, the script stops and shows an error.

## Install

```bash
git clone https://github.com/SyMihad/xampp-linux-starter.git
cd xampp-linux-starter
sudo cp startlampp /usr/local/bin/
sudo chmod +x /usr/local/bin/startlampp
```

## Usage

```bash
startlampp
```

It will ask for your password, because stopping services and starting XAMPP need `sudo`.

## Requirements

- XAMPP installed at `/opt/lampp` (the default location)
- A system that uses `systemctl` and names the Apache service `apache2` (Ubuntu, Debian, Pop!_OS, Mint, and similar)

## Tip: stop system Apache from starting at boot

If you never use the system Apache, you can disable it permanently:

```bash
sudo systemctl disable apache2
```

## License

MIT
