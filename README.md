# Finary for Gloom

Independent, read-only Finary portfolio connector for Gloom. This distribution
repository contains the compiled plugin and the bilingual project site.

[Français](https://lbonvarl.github.io/gloom-finary/) ·
[English](https://lbonvarl.github.io/gloom-finary/en/)

```sh
gloom install lbonvarl/gloom-finary
```

Gloom 0.20.20 or newer is recommended. The connector requires Python 3.10+
and a local [finary_uapi](https://github.com/lbonvarl/finary_uapi/releases)
session. On macOS or Linux, this sets up finary_uapi in the folder the
connector uses by default and signs in; `signin` asks for your Finary login:

```sh
install -d -m 700 "$HOME/.config/finary_uapi"
cd "$HOME/.config/finary_uapi"
umask 077
python3 -m venv .venv
.venv/bin/python -m pip install "https://github.com/lbonvarl/finary_uapi/releases/download/v0.4.0/finary_uapi-0.4.0-py3-none-any.whl"
.venv/bin/python -m finary_uapi signin
```

Then add a Finary profile in Gloom's Brokers panel and sync; the defaults need
no path. The site covers Windows, manual installation, and data handling.

License MIT.
