# ZTE-f680-backdoor
This is a backdoor for zte router i try it already on f680 i dont know if it working on other models 

# ZTE ZXHN FactoryMode Telnet Unlocker & Auto Login

A Python script that authenticates against ZTE routers via the `webFac` / `webFacEntry` FactoryMode flow, extracts Telnet credentials, and opens an interactive Telnet session with automatic login (falling back to `busybox` or system `telnet` if socket login fails).

## Features

- **FactoryMode Authentication (`WebFac`)**: Executes `reset`, `request_factory_mode`, `send_sq` (v1 / v2 with AES key pool derivation), `send_info`, and `check_login_auth`.
- **Credential Extraction**: Decrypts the `FactoryMode.gch?mode=2` response and parses the Telnet `user` and `pass`.
- **Automatic Telnet Login**: Connects over TCP to port `23` (or a custom port), sends credentials when prompted, and provides an interactive shell loop.
- **Client Fallback**: Falls back to `busybox telnet` or system `telnet` if the raw socket session encounters an error.

## Installation

1. Ensure **Python 3.8+** is installed.
2. Install the required dependencies:

      """bash"""
pip install requests pycryptodome





____________________________________________________ arabic _____________________________________________________________


# ZTE ZXHN FactoryMode Telnet Unlocker & Auto Login

Script b Python kay-authentifier 3la tariq `webFac` / `webFacEntry` (FactoryMode) f ZTE routers, kay-jib `username` o `password` dyal Telnet, o kay-f-t-7 Telnet shell b auto-login (m3a fallback l `busybox` wla `telnet` ila khsser socket).

## Features

- **FactoryMode Auth (`WebFac`)**: Kay-jrrb l-flow dyal `reset`, `request_factory_mode`, `send_sq` (v1 / v2 m3a AES-128/192 ECB key derivation), `send_info`, o `check_login_auth`.
- **Credential Extraction**: Kay-dekripter `FactoryMode.gch?mode=2` o kay-kharrej `user` o `pass` dyal Telnet.
- **Auto Telnet Login**: Kay-connecti l port `23` (awla port li t-khtar), kay-sifet credentials melli kay-ban prompt, o kay-3tik interactive shell.
- **Fallback Client**: Ila wqa3 mochkil f socket login, kay-jrrb `busybox telnet` wla system `telnet`.

## Installation

1. T-akked bli 3ndek **Python 3.8+** m-installé.
2. Installi l-packages li m7tajhom l-code:

```bash
pip install requests pycryptodome
