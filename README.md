# ETH VPN CLI

Small macOS wrapper for Cisco Secure Client / AnyConnect that auto-connects to the VPN without prompting for a password or two-factor authentication code. Instead, it:

- reads your VPN password from macOS Keychain
- reads your TOTP seed from macOS Keychain to generate a 2FA code
- reads existing Cisco GUI VPN profiles for the connection host
- closes the Cisco GUI before connecting, because Cisco allows only one frontend to own connect control
- opens the Cisco GUI after a successful CLI connection so the status is visible
- generates the current 6-digit TOTP code locally
- feeds username, password, and OTP to Cisco's `vpn -s connect` CLI

Use this only if it is allowed by your employer's VPN and MFA policy.

## Setup

Make the script executable:

```sh
chmod +x bin/cisco-vpn
```

Run the one-time setup:

```sh
bin/cisco-vpn setup
```

The script will ask for:

- Cisco CLI path, usually `/opt/cisco/secureclient/bin/vpn`
- VPN host, defaulting to the first Cisco GUI profile it finds
- VPN username
- VPN group/profile, if your Cisco login asks for one
- Keychain item names

For the VPN password and TOTP seed, macOS `security` prompts directly. They are stored in Keychain, not in the repo config.

## Connect

```sh
bin/cisco-vpn connect
```

Useful commands:

```sh
bin/cisco-vpn status
bin/cisco-vpn profiles
bin/cisco-vpn close-gui
bin/cisco-vpn open-gui
bin/cisco-vpn disconnect
bin/cisco-vpn otp
bin/cisco-vpn doctor
```

## Config

Non-secret config is stored at:

```text
~/.config/cisco-vpn-auto/config
```

You can override values without editing the config:

```sh
CISCO_VPN_HOST=vpn.example.com bin/cisco-vpn connect
bin/cisco-vpn connect --host vpn.example.com --user your.name
CISCO_VPN_CLOSE_GUI=0 bin/cisco-vpn connect
bin/cisco-vpn connect --no-close-gui
CISCO_VPN_REOPEN_GUI=0 bin/cisco-vpn connect
bin/cisco-vpn connect --no-reopen-gui
CISCO_VPN_CONNECT_RETRIES=4 bin/cisco-vpn connect
```

If your VPN asks an extra question after the OTP, set `CISCO_VPN_EXTRA_RESPONSES` to newline-separated answers:

```sh
CISCO_VPN_EXTRA_RESPONSES=$'y' bin/cisco-vpn connect
```

## Notes

Cisco profiles vary. This script sends responses in this order:

```text
group, if configured
username
password
current TOTP code
optional extra responses
```

If your profile does not prompt for a group, leave the group blank during setup. If your profile prompts for group selection first, set it to the exact group name or menu number Cisco expects.

On this machine, the GUI profile is read from:

```text
/opt/cisco/secureclient/vpn/profile/staff-net.xml
```

That profile provides `sslvpn.ethz.ch/staff-net`. It does not contain your password or MFA seed.

Cisco Secure Client exposes the VPN state through the shared service, so opening the GUI after a CLI connection is fine and it should show the active connection. Starting a new connection from the CLI while the GUI is already open can fail with `Connect capability is unavailable`; this wrapper closes the GUI frontend before connecting by default, then opens it after the CLI connect succeeds.

If Cisco has not released the GUI's connect lock immediately after the app closes, the wrapper waits briefly and retries transient `Connect capability is unavailable` failures.
