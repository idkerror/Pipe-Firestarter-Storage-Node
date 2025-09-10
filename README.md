

# 🚀 Introduction  

Pipe Firestarter is a **decentralized storage and delivery layer**, designed as a blockchain-powered alternative to Google Drive + Cloudflare. Instead of trusting a single provider, it distributes files across multiple independent nodes, ensuring **speed, security, and censorship resistance**.  

Powered by **Solana**, Firestarter already hosts over **1 petabyte** of blockchain history, reducing validator sync times by nearly **30%**.  

Users can:  
- Upload files or entire folders  
- Encrypt content for privacy  
- Share content globally with low latency  

💰 Payments are handled with **$PIPE tokens** (Devnet).  
1 PIPE ≈ 1 GB of storage.  
When tokens are spent for storage, they are **burned and re-minted**, rewarding node operators so the **community, not corporations, runs the infra**.  

👉 In short: Firestarter = **Decentralized Storage + CDN + Edge Compute** at a fraction of the cost.  



---

# ⚙️ Requirements  

### Update & upgrade packages
```
sudo apt update && sudo apt upgrade -y
```

```
sudo apt install curl iptables build-essential git wget lz4 jq make gcc postgresql-client nano automake autoconf tmux htop nvme-cli libgbm1 pkg-config libssl-dev tar clang bsdmainutils ncdu unzip libleveldb-dev libclang-dev ninja-build -y
```

## 🦀 Install Rustup

* **For Linux**

```
curl https://sh.rustup.rs -sSf | sh
```

```
source $HOME/.cargo/env
```

* **For MacOS**

```
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
```

```
source $HOME/.cargo/env
```

Check version

```
rustc --version
cargo --version
```

---

## 🔧 Installation

### Clone Repo


```
git clone https://github.com/PipeNetwork/pipe.git
cd pipe
```

### Install CLI

```
cargo install --path .
```

### Verify The Installation

```
pipe -h
```

### 👤 User Setup

>Create new user

```
pipe new-user <your_username>
```

- Replace <your_username> with your Name
- Must Save `Solana Pubkey`

### Set password

```
pipe set-password
```

>Use a strong password


### Save Your `Credentials`

>Open the file and save all the credentials of it.

```
nano ~/.pipe-cli.json
```
>Ctrl + X to exit

---
## 🎁 Referral Program

Earn PIPE tokens by referring friends to the Pipe Network!

#### How It Works

1. **Generate Your Code**: Run `pipe referral generate` to get your unique referral code
2. **Share**: Give your code to friends who want to join Pipe Network
3. **Earn**: Receive 100 PIPE tokens when they complete a qualifying swap (1+ DevNet SOL)

#### Program Rules

- **Minimum Swap**: Referred user must swap at least 1 DevNet SOL to activate reward
- **Reward Amount**: 100 PIPE tokens per successful referral
- **Processing Time**: Rewards may take up to 24 hours to process
- **Fraud Prevention**: All referrals are subject to automated fraud checks
- **DevNet SOL**: Get free DevNet SOL at [https://faucet.solana.com/](https://faucet.solana.com/)

#### Commands

```
pipe referral apply STEVEROG-GICA
```

#### Get Your referral code:

```
pipe referral generate
```

#### Check your referral stats

```
pipe referral show
```

---

### 🔄 Swap SOL → PIPE

* Get Devnet SOL from [Faucet](https://faucet.solana.com/)

* Swap to PIPE:

```
pipe  swap-sol-for-pipe <AMOUNT_SOL>
```
> Minimum: 1 SOL

---


## 📂 File Operations

#### Upload a file

```
pipe upload-file <FILE_PATH> <FILE_NAME>
```
* Replace <FILE_PATH> & <FILE_NAME> with their actual name & path
* Don’t upload private keys or personal documents.
* For home directory use `~/filename`

#### Create a public link

```
pipe create-public-link <FILE_NAME>
```

* >Replace `<FILE_NAME>` which you have used earlier while uploading a file.
<img width="1182" height="332" alt="image" src="https://github.com/user-attachments/assets/61221d93-2592-4fc2-a1d3-cbf56a101971" />


#### Check token usage

```
pipe token-usage
```
* For more CLI options, check the [official repo](https://github.com/PipeNetwork/pipe).

# Get 🔥Firestarter Role

* Join the [Discord](https://discord.gg/pp5qnXjCgt)
* GO TO `#FIRE-STARTER-SHARE` and upload your file link & screenshot
* Upload new files daily and share on discord and X.
<img width="1280" height="312" alt="image" src="https://github.com/user-attachments/assets/0630a0a9-33f7-49ed-9225-5c845a3ef925" />

* Wait for 6 to 7 day to get Firestarter Role

✅ Done! You’ve earned the Firestarter role.

Thank you for supporting Firestarter!

## Delete Pipe Firestarter Storage Node
```
cargo uninstall pipe
```
```
rm -rf ~/pipe
rm -f ~/.pipe-cli.json
rm -rf ~/.config/pipe
rm -rf ~/.local/share/pipe
```


