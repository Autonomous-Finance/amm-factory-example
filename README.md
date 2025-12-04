# AMM Factory Example

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Status: Archived](https://img.shields.io/badge/Status-Archived-red.svg)](https://github.com/autonomous-finance/amm-factory-example)
[![Lua](https://img.shields.io/badge/Lua-2C2D72?style=flat&logo=lua&logoColor=white)](https://www.lua.org/)

> **⚠️ ARCHIVED REPOSITORY**
>
> This project is **archived** and **no longer maintained**. It is provided as-is for educational and reference purposes only. There will be no further updates, bug fixes, or security patches. Use at your own risk.

---

## Acknowledgements

This project was initially developed by **Autonomous Research**.

## Overview

This repository contains an example implementation of an **Automated Market Maker (AMM) Factory** on the **AO** computer. It allows for the spawning and initialization of AMM processes for token pairs, following the Bark specification.

## Features

-   **Factory Pattern**: Spawns new AMM processes on demand.
-   **Token Pair Support**: Configurable for any two AO-compatible tokens.
-   **Liquidity Provision**: Add/Remove liquidity with slippage protection.
-   **Swapping**: Swap between tokens with fee handling.
-   **Price Discovery**: Query current prices and reserves.

## Architecture

The system consists of:
1.  **Factory Process**: Receives `Spawn-AMM` messages and spawns a new AO process.
2.  **AMM Process**: The spawned process which is initialized with the AMM code (`amm.lua`).

## Usage

### Prerequisites

-   [AO](https://ao.arweave.dev/) environment setup.
-   Two existing Token processes (Token A and Token B).

### Deployment

1.  **Deploy the Factory**:
    Deploy the code in `process.lua` to your factory process.

2.  **Spawn an AMM**:
    Send a message to the Factory process to spawn a new AMM for a token pair.

    ```lua
    Send({
        Target = "<FACTORY_PROCESS_ID>",
        Action = "Spawn-AMM",
        ["Token-A"] = "<TOKEN_A_PROCESS_ID>",
        ["Token-B"] = "<TOKEN_B_PROCESS_ID>",
        Name = "My-Test-AMM"
    })
    ```

3.  **Monitor Creation**:
    Wait a few moments for the AMM process to spawn. You can poll for pending AMMs:

    ```lua
    Send({
        Target = "<FACTORY_PROCESS_ID>",
        Action = "Get-Pending-AMM-Count"
    })
    ```

4.  **Initialize the AMM**:
    Once spawned, the factory will receive a notification. You can then trigger initialization:

    ```lua
    Send({
        Target = "<FACTORY_PROCESS_ID>",
        Action = "Init-AMM"
    })
    ```

5.  **Retrieve AMM Process ID**:
    You can retrieve the Process ID of the spawned AMM using the original message ID or the deployer address:

    ```lua
    Send({
        Target = "<FACTORY_PROCESS_ID>",
        Action = "Get-Process-Id",
        ["Original-Message-Id"] = "<ORIGINAL_MESSAGE_ID>"
    })
    ```

6.  **Provide Liquidity**:
    Send tokens to the newly created AMM process with the `X-Action = Provide` tag. You must send both tokens.

    ```lua
    -- Send Token A
    Send({
        Target = "<TOKEN_A_PROCESS_ID>",
        Action = "Transfer",
        Recipient = "<AMM_PROCESS_ID>",
        Quantity = "100000",
        ["X-Action"] = "Provide",
        ["X-Slippage-Tolerance"] = "1"
    })

    -- Send Token B
    Send({
        Target = "<TOKEN_B_PROCESS_ID>",
        Action = "Transfer",
        Recipient = "<AMM_PROCESS_ID>",
        Quantity = "100000",
        ["X-Action"] = "Provide",
        ["X-Slippage-Tolerance"] = "1"
    })
    ```

## Security & Disclaimer

This code has **NOT** been audited. It is an example implementation and should not be used in production without thorough review and testing.

**Autonomous Research** assumes no liability for any issues, losses, or damages arising from the use of this code.

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.
