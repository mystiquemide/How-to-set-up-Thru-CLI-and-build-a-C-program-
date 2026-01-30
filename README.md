# How-to-set-up-Thru-CLI-and-build-a-C-program-
This guide will show you how to install the Thru CLI and build a C program on Thru
### How to set up the Thru CLI and build a C program 

## Introduction to Thru 

Thru is a high-performance blockchain network optimised for ultra-low latency and ultra-high throughput. Built for developers who need enterprise-grade reliability and speed.

## Features of Thru

- Developer-friendly-runtime
- Ultra-High Performance

Today, we will be building a C program on Thru using Rust, Thru CLI

## Requirements

- Rust
- Thru CLI
- Buf CLI
- Thru C SDK
- RISC-V Toolchain

## Step 1: Installing thru CLI

## 1. Install Dependencies
```
sudo apt update && sudo apt install -y build-essential pkg-config libssl-dev protobuf-compiler libclang-dev clang npm
```

It will ask you for a password; do well to enter your WSL password

Dependencies will be installed, although it may take some time tho

<img width="2074" height="1174" alt="image" src="https://github.com/user-attachments/assets/afa4bd1c-c7c8-4c78-9d79-2d7691a3dceb" />


## 2. Install Buff CLI
```
curl -sSL https://buf.build/install.sh | bash
```

<img width="1361" height="411" alt="image" src="https://github.com/user-attachments/assets/9c35d718-bffd-41dd-bf30-7d9316af025d" />


## 3. Install Rust
```
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
```

Press enter to accept the default installation

<img width="2074" height="1174" alt="image" src="https://github.com/user-attachments/assets/d2bc6559-46f5-4616-ad56-d82d34786b1b" />



### 4.  Set up Rust environment
```
source $HOME/.cargo/env
```

### 5. Install Thru CLI
```
cargo install thru-cli --locked
```

<img width="2074" height="1174" alt="image" src="https://github.com/user-attachments/assets/1fa4b548-b03f-419f-b1c0-83b8c14f45e9" />

<img width="2074" height="1174" alt="image" src="https://github.com/user-attachments/assets/b604034c-c03e-43c5-b9dd-2bb6de77b776" />


### 6. Verify the installation
```
thru-cli --version
```
<img width="1297" height="289" alt="image" src="https://github.com/user-attachments/assets/95375fb3-94f8-474c-b3f5-4d2d41e5d517" />


### 7. Run a test
```
thru-cli getversion
```

its expected to fail normally cause it can't connect to a local node that does not exist. We will fix that soon 

### 8. Connect to the network
We need to edit the config file. Run this command to open the settings:

```
nano ~/.thru/cli/config.yaml
```

<img width="2228" height="1328" alt="j2NtfHMOwv" src="https://github.com/user-attachments/assets/d1339231-c7ec-4eb2-971c-d6076f0bbd9d" />


Replace the RPC with this : 
```
https://grpc.alphanet.thruput.org
```

**To Save & Exit:** Press `Ctrl+O`, then `Enter`, then `Ctrl+X`

### 9. Now, try the version command again

It should work this time 
```
thru-cli getversion
```
If you see a version number returned from the remote server, you are in!


## Step 2: Creating a Wallet

### 1. Create Folder
```
mkdir -p ~/.thru/cli
```
This command will create the thru folder

### 2. Create a Wallet

Now that the CLI is installed and connected, let's create your identity on the network.

Run this command to create a new keypair named `my-wallet` (you can change the name if you want):
```
thru-cli keys generate default
```

### 4. Fund the wallet
Your wallet currently has 0 tokens, so you can't pay for transactions yet. We need to ask the `Faucet` for free test money.
Run this command
```
thru-cli account create default
```
Your account will be funded automatically.

⚠️ IMPORTANT:
The terminal will print out a Private Key or a Seed Phrase (a list of random words).
Copy this immediately and paste it into a secure note or write it down.
If you lose this, you lose access to the wallet forever.

<img width="2057" height="804" alt="JxIauMZNxq" src="https://github.com/user-attachments/assets/b61190a5-efa3-4fb7-81df-c812293f8525" />


## Step 3: Install & Setup

## 1. Open your terminal and paste this:
```
export PATH="$HOME/.cargo/bin:/usr/local/bin:/usr/bin:/bin" && thru-cli dev toolchain install 
```
(This installs RISC-V toolchain you need to compile C code.

<img width="2074" height="796" alt="WindowsTerminal_6r4xl8fim4" src="https://github.com/user-attachments/assets/d89280ed-25e8-4929-a837-3a7d0c64f91e" />

### 2. Install Thru SDK
```
thru-cli dev sdk install c
```

<img width="2063" height="700" alt="WindowsTerminal_Ew9BRPReuL" src="https://github.com/user-attachments/assets/e954987a-ddeb-4dbd-9f10-46e6c51e3c46" />


### 3. Create Project Directory
```
mkdir -p my-thru-project/examples
cd my-thru-project
```
<img width="1856" height="285" alt="Zlxw8yXzay" src="https://github.com/user-attachments/assets/e5d9d020-123b-49e0-8d54-d0fec8f405f8" />

### 4. Create Build Configuration

Create a `GNUmakefile` in your project root
```
cat > GNUmakefile << 'EOF'
BASEDIR:=$(CURDIR)/build
THRU_C_SDK_DIR:=$(HOME)/.thru/sdk/c/thru-sdk
include $(THRU_C_SDK_DIR)/thru_c_program.mk
EOF
```

### 5. Create Local.mk
```
cat > examples/Local.mk << 'EOF'
$(call make-bin,tn_counter_program_c,tn_counter_program,,-ltn_sdk)
EOF
```

### 6. Create a header file 
```
cat > examples/tn_counter_program.h << 'EOF'
#ifndef TN_COUNTER_PROGRAM_H
#define TN_COUNTER_PROGRAM_H

#include <thru-sdk/c/tn_sdk.h>

#define TN_COUNTER_ERR_INVALID_INSTRUCTION_DATA_SIZE (0x1000UL)
#define TN_COUNTER_ERR_INVALID_INSTRUCTION_TYPE      (0x1001UL)
#define TN_COUNTER_ERR_ACCOUNT_CREATE_FAILED         (0x1002UL)
#define TN_COUNTER_ERR_ACCOUNT_SET_WRITABLE_FAILED   (0x1003UL)
#define TN_COUNTER_ERR_ACCOUNT_RESIZE_FAILED         (0x1004UL)
#define TN_COUNTER_ERR_ACCOUNT_DATA_ACCESS_FAILED    (0x1005UL)

#define TN_COUNTER_INSTRUCTION_CREATE    (0U)
#define TN_COUNTER_INSTRUCTION_INCREMENT (1U)

typedef struct __attribute__((packed)) {
    uint instruction_type;
    ushort account_index;
    uchar counter_program_seed[TN_SEED_SIZE];
    uint proof_size;
} tn_counter_create_args_t;

typedef struct __attribute__((packed)) {
    uint instruction_type;
    ushort account_index;
} tn_counter_increment_args_t;

typedef struct __attribute__((packed)) {
    ulong counter_value;
} tn_counter_account_t;

#endif
EOF
```

### 7. Create an implementation file
```
cat > examples/tn_counter_program.c << 'EOF'
#include <stddef.h>
#include <thru-sdk/c/tn_sdk.h>
#include <thru-sdk/c/tn_sdk_syscall.h>
#include "tn_counter_program.h"

static void handle_create_counter(uchar const *instruction_data, ulong instruction_data_sz TSDK_PARAM_UNUSED) {
    tn_counter_create_args_t const *args = (tn_counter_create_args_t const *)instruction_data;

    ushort account_idx = args->account_index;

    uchar const *proof_data = NULL;
    if (args->proof_size > 0) {
        proof_data = instruction_data + sizeof(tn_counter_create_args_t);
    }

    ulong result = tsys_account_create(account_idx, args->counter_program_seed, proof_data, args->proof_size);
    if (result != TSDK_SUCCESS) {
        tsdk_revert(TN_COUNTER_ERR_ACCOUNT_CREATE_FAILED);
    }

    result = tsys_set_account_data_writable(account_idx);
    if (result != TSDK_SUCCESS) {
        tsdk_revert(TN_COUNTER_ERR_ACCOUNT_SET_WRITABLE_FAILED);
    }

    result = tsys_account_resize(account_idx, sizeof(tn_counter_account_t));
    if (result != TSDK_SUCCESS) {
        tsdk_revert(TN_COUNTER_ERR_ACCOUNT_RESIZE_FAILED);
    }

    void* account_data = tsdk_get_account_data_ptr(account_idx);
    if (account_data == NULL) {
        tsdk_revert(TN_COUNTER_ERR_ACCOUNT_DATA_ACCESS_FAILED);
    }

    tn_counter_account_t* counter_account = (tn_counter_account_t*)account_data;
    counter_account->counter_value = 0UL;

    tsdk_return(TSDK_SUCCESS);
}

static void handle_increment_counter(uchar const *instruction_data, ulong instruction_data_sz TSDK_PARAM_UNUSED) {
    tn_counter_increment_args_t const *args = (tn_counter_increment_args_t const *)instruction_data;

    ushort account_idx = args->account_index;

    void* account_data = tsdk_get_account_data_ptr(account_idx);
    if (account_data == NULL) {
        tsdk_revert(TN_COUNTER_ERR_ACCOUNT_DATA_ACCESS_FAILED);
    }

    ulong result = tsys_set_account_data_writable(account_idx);
    if (result != TSDK_SUCCESS) {
        tsdk_revert(TN_COUNTER_ERR_ACCOUNT_SET_WRITABLE_FAILED);
    }

    tn_counter_account_t* counter_account = (tn_counter_account_t*)account_data;
    counter_account->counter_value++;

    tsys_emit_event((uchar const *)&counter_account->counter_value, sizeof(ulong));

    tsdk_return(TSDK_SUCCESS);
}

TSDK_ENTRYPOINT_FN void start(uchar const *instruction_data, ulong instruction_data_sz) {
    if (instruction_data_sz < sizeof(uint)) {
        tsdk_revert(TN_COUNTER_ERR_INVALID_INSTRUCTION_DATA_SIZE);
    }

    uint const *instruction_type = (uint const *)instruction_data;

    switch (*instruction_type) {
        case TN_COUNTER_INSTRUCTION_CREATE:
            if (instruction_data_sz < sizeof(tn_counter_create_args_t)) {
                tsdk_revert(TN_COUNTER_ERR_INVALID_INSTRUCTION_DATA_SIZE);
            }
            tn_counter_create_args_t const *create_args = (tn_counter_create_args_t const *)instruction_data;
            ulong expected_size = sizeof(tn_counter_create_args_t) + create_args->proof_size;

            if (instruction_data_sz != expected_size) {
                tsdk_revert(TN_COUNTER_ERR_INVALID_INSTRUCTION_DATA_SIZE);
            }

            handle_create_counter(instruction_data, instruction_data_sz);
            break;

        case TN_COUNTER_INSTRUCTION_INCREMENT:
            if (instruction_data_sz != sizeof(tn_counter_increment_args_t)) {
                tsdk_revert(TN_COUNTER_ERR_INVALID_INSTRUCTION_DATA_SIZE);
            }
            handle_increment_counter(instruction_data, instruction_data_sz);
            break;

        default:
            tsdk_revert(TN_COUNTER_ERR_INVALID_INSTRUCTION_TYPE);
    }

    tsdk_revert(TN_COUNTER_ERR_INVALID_INSTRUCTION_TYPE);
}
EOF
```

### 8. Build the program
```
make
```

### 9. Check if it bwas uilt successfully
```
ls -lh build/thruvm/bin/tn_counter_program_c.bin
```

If you see the file, you're ready to deploy!


<img width="2074" height="1174" alt="WindowsTerminal_qX71GuQbR7" src="https://github.com/user-attachments/assets/c731b2c6-1807-431b-8a65-6dbb505cd7a2" />




