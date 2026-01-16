# Clawdbot Signal Setup Guide

This guide provides detailed instructions on how to set up [Clawdbot](https://clawd.bot) with Signal using `signal-cli`.

## Overview

Clawdbot integrates with Signal using `signal-cli`, a command-line interface for the Signal messenger. The Gateway communicates with `signal-cli` over a local HTTP JSON-RPC interface.

## Prerequisites

1.  **Java Runtime Environment (JRE) 21**: `signal-cli` requires Java 21 or later.
2.  **signal-cli**: The command-line tool itself.
3.  **Signal Account**: A dedicated phone number for the bot is strongly recommended to avoid loop issues and message conflicts with your personal device.

## Step 1: Install signal-cli

### macOS

Using Homebrew:
```bash
brew install signal-cli
```

### Linux (Debian/Ubuntu)

1.  Install Java 21 (or later):
    ```bash
    sudo apt update
    sudo apt install openjdk-21-jre
    ```

2.  Install `signal-cli` (check [GitHub releases](https://github.com/AsamK/signal-cli/releases) for the latest version):
    ```bash
    export VERSION="0.13.3" # Check for latest version
    wget https://github.com/AsamK/signal-cli/releases/download/v${VERSION}/signal-cli-${VERSION}-Linux.tar.gz
    sudo tar xf signal-cli-${VERSION}-Linux.tar.gz -C /opt
    sudo ln -sf /opt/signal-cli-${VERSION}/bin/signal-cli /usr/local/bin/
    ```

### Windows

1.  Install a Java 21 JRE (e.g., from [Adoptium](https://adoptium.net/)).
2.  Download the latest `signal-cli` zip file from [GitHub releases](https://github.com/AsamK/signal-cli/releases).
3.  Extract the zip file.
4.  Add the `bin` directory to your system `PATH`.

## Step 2: Link or Register Account

You need to connect `signal-cli` to a Signal account.

### Option A: Link to an existing device (Recommended)

This is the easiest method if you already have the bot's Signal account set up on a phone (e.g., an old phone or a dual-sim setup).

1.  Run the link command to generate a QR code string:
    ```bash
    signal-cli link -n "Clawdbot"
    ```
    (On Linux, you might need to generate a QR code image. `signal-cli` outputs a `tsdevice:/...` URI. You can convert this to a QR code using a tool like `qrencode` or an online generator).

2.  Open Signal on your phone.
3.  Go to **Settings > Linked Devices > + (Add)**.
4.  Scan the QR code.

### Option B: Register a new number

If you have a number that is receiving SMS but isn't on a phone:

1.  Request a verification code (SMS):
    ```bash
    signal-cli -a +15551234567 register
    ```
    (Replace `+15551234567` with your bot's number in E.164 format).

2.  Verify with the code you received:
    ```bash
    signal-cli -a +15551234567 verify 123-456
    ```

## Step 3: Configure Clawdbot

Edit your Clawdbot configuration file, typically located at `~/.clawdbot/clawdbot.json`.

Add the `signal` configuration block:

```json5
{
  // ... other config ...
  signal: {
    enabled: true,
    // The E.164 number of the bot account
    account: "+15551234567",
    // Path to signal-cli executable (optional if in PATH)
    cliPath: "signal-cli",
    // Access policy for Direct Messages
    dmPolicy: "pairing",
    // Allow list for pairing/open access
    // Add your personal number here so you can talk to the bot
    allowFrom: ["+15557654321"]
  }
}
```

### Configuration Options

-   `enabled`: Set to `true` to enable the provider.
-   `account`: The phone number of the bot (must match the one used in `signal-cli`).
-   `dmPolicy`:
    -   `"pairing"` (Recommended): Unknown users must be approved via a pairing code.
    -   `"allowlist"`: Only users in `allowFrom` can message.
    -   `"open"`: Anyone can message (requires `allowFrom: ["*"]`).
-   `allowFrom`: List of allowed phone numbers (E.164 format).

## Step 4: Run and Pair

1.  Start the Clawdbot Gateway:
    ```bash
    clawdbot gateway
    ```

2.  **Pairing (if dmPolicy is "pairing")**:
    -   Send a message (e.g., "Hello") to the bot's Signal number from your personal Signal account.
    -   The bot will reply with a pairing code (e.g., "Verification code: ABCD-1234").
    -   On the machine running Clawdbot, approve the pairing:
        ```bash
        clawdbot pairing approve signal ABCD-1234
        ```
    -   Your number is now added to the local allowlist.

## Troubleshooting

-   **"Unregistered user" error**: Ensure `signal-cli` is linked/registered correctly. Run `signal-cli -a +1555... receive` manually to test.
-   **Java errors**: Verify Java 21+ is installed (`java -version`).
-   **Permissions**: Ensure the user running `clawdbot` has read/write access to the `signal-cli` data directory (usually `~/.local/share/signal-cli`).

For more details, refer to the [official documentation](https://docs.clawd.bot/signal).
