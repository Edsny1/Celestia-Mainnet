Here is the clean, professional, and well-structured English installation guide for a **Celestia Mainnet** node, integrated with **Cosmovisor** for your GitHub repository.

---

# Celestia Mainnet Node Installation Guide (`celestia`)

## 📋 Hardware Requirements

| Component | Minimum | Recommended |
| --- | --- | --- |
| **CPU** | 4 Cores | 8 Cores |
| **RAM** | 8 GB | 16 GB |
| **SSD** | 500 GB NVMe | 1 TB NVMe |
| **OS** | Ubuntu 22.04 | Ubuntu 22.04 |

## 🛠 Installation Steps

### 1. System Update & Dependencies

```bash
sudo apt update && sudo apt upgrade -y
sudo apt install curl git wget htop tmux build-essential jq make lz4 gcc unzip -y

```

### 2. Install Go

```bash
cd $HOME
VER="1.24.1"
wget "https://golang.org/dl/go$VER.linux-amd64.tar.gz"
sudo rm -rf /usr/local/go
sudo tar -C /usr/local -xzf "go$VER.linux-amd64.tar.gz"
rm "go$VER.linux-amd64.tar.gz"
[ ! -f ~/.bash_profile ] && touch ~/.bash_profile
echo "export PATH=$PATH:/usr/local/go/bin:~/go/bin" >> ~/.bash_profile
source $HOME/.bash_profile
mkdir -p ~/go/bin

```

### 3. Configure Environment Variables

```bash
echo "export WALLET="wallet"" >> $HOME/.bash_profile
echo "export MONIKER="test"" >> $HOME/.bash_profile
echo "export CELESTIA_CHAIN_ID="celestia"" >> $HOME/.bash_profile
echo "export CELESTIA_PORT="40"" >> $HOME/.bash_profile
source $HOME/.bash_profile

```

### 4. Install Binary & Cosmovisor

We set up **Cosmovisor** to handle automatic upgrades seamlessly when the chain hits specific fork heights.

```bash
# Install Cosmovisor
go install github.com/cosmos/cosmos-sdk/cosmovisor/cmd/cosmovisor@latest

# Clone and build Celestia binary
cd $HOME 
rm -rf celestia-app 
git clone https://github.com/celestiaorg/celestia-app.git 
cd celestia-app/ 
APP_VERSION=v8.0.8
git checkout tags/$APP_VERSION -b $APP_VERSION 
make install

# Prepare Cosmovisor directory structure
mkdir -p $HOME/.celestia-app/cosmovisor/genesis/bin
mkdir -p $HOME/.celestia-app/cosmovisor/upgrades
cp $(which celestia-appd) $HOME/.celestia-app/cosmovisor/genesis/bin/

# Create a symlink for global access
sudo ln -s $HOME/.celestia-app/cosmovisor/genesis/bin/celestia-appd /usr/local/bin/celestia-appd -f

```

### 5. Node Configuration & Initialization

```bash
celestia-appd config node tcp://localhost:${CELESTIA_PORT}657
celestia-appd config keyring-backend os
celestia-appd config chain-id celestia
celestia-appd init $MONIKER --chain-id celestia

# Download Genesis and Addrbook
wget -O $HOME/.celestia-app/config/genesis.json https://server-1.itrocket.net/mainnet/celestia/genesis.json
wget -O $HOME/.celestia-app/config/addrbook.json  https://server-1.itrocket.net/mainnet/celestia/addrbook.json

# Set Seeds and Peers
SEEDS="12ad7c73c7e1f2460941326937a039139aa78884@celestia-mainnet-seed.itrocket.net:40656"
PEERS="d535cbf8d0efd9100649aa3f53cb5cbab33ef2d6@celestia-mainnet-peer.itrocket.net:26656,bf40271a7abdc7fcf5e2f6929c54dcb6e88c7541@57.129.87.205:26656,e2f538a76fe1276fc9e0acdf79330c935c1df3a9@5.83.152.172:26656,c2537e2f23fa20514653422921a5c056372e65f7@216.106.185.50:40656,c04516cd6cb0e8980dd95a8ea4d6d4aabfd4d984@65.109.19.189:11656"
sed -i -e "/^\[p2p\]/,/^\[/{s/^[[:space:]]*seeds *=.*/seeds = \"$SEEDS\"/}" -e "/^\[p2p\]/,/^\[/{s/^[[:space:]]*persistent_peers *=.*/persistent_peers = \"$PEERS\"/}" $HOME/.celestia-app/config/config.toml

# Customize Ports in app.toml
sed -i.bak -e "s%:1317%:${CELESTIA_PORT}317%g; s%:8080%:${CELESTIA_PORT}080%g; s%:9090%:${CELESTIA_PORT}090%g; s%:9091%:${CELESTIA_PORT}091%g; s%:8545%:${CELESTIA_PORT}545%g; s%:8546%:${CELESTIA_PORT}546%g; s%:6065%:${CELESTIA_PORT}065%g" $HOME/.celestia-app/config/app.toml

# Customize Ports in config.toml
sed -i.bak -e "s%:26658%:${CELESTIA_PORT}658%g; s%:26657%:${CELESTIA_PORT}657%g; s%:6060%:${CELESTIA_PORT}060%g; s%:26656%:${CELESTIA_PORT}656%g; s%^external_address = \"\"%external_address = \"$(wget -qO- eth0.me):${CELESTIA_PORT}656\"%; s%:26660%:${CELESTIA_PORT}660%g" $HOME/.celestia-app/config/config.toml

# Config Pruning, Prometheus, and Indexer
sed -i -e "s/^pruning *=.*/pruning = \"custom\"/" $HOME/.celestia-app/config/app.toml 
sed -i -e "s/^pruning-keep-recent *=.*/pruning-keep-recent = \"100\"/" $HOME/.celestia-app/config/app.toml
sed -i -e "s/^pruning-interval *=.*/pruning-interval = \"19\"/" $HOME/.celestia-app/config/app.toml
sed -i 's|minimum-gas-prices =.*|minimum-gas-prices = "0.002utia"|g' $HOME/.celestia-app/config/app.toml
sed -i -e "s/prometheus = false/prometheus = true/" $HOME/.celestia-app/config/config.toml
sed -i -e "s/^indexer *=.*/indexer = \"null\"/" $HOME/.celestia-app/config/config.toml

```

### 6. Create Systemd Service (Using Cosmovisor)

```bash
sudo tee /etc/systemd/system/celestia-appd.service > /dev/null <<EOF
[Unit]
Description=Celestia Mainnet Node (Cosmovisor)
After=network-online.target

[Service]
User=$USER
WorkingDirectory=$HOME/.celestia-app
ExecStart=$(which cosmovisor) run start --home $HOME/.celestia-app
Restart=on-failure
RestartSec=5
LimitNOFILE=65535
Environment="DAEMON_NAME=celestia-appd"
Environment="DAEMON_HOME=$HOME/.celestia-app"
Environment="DAEMON_ALLOW_STRUCTURAL_ADDIONS=true"
Environment="UNSAFE_SKIP_BACKUP=true"

[Install]
WantedBy=multi-user.target
EOF

sudo systemctl daemon-reload
sudo systemctl enable celestia-appd

```

### 7. Apply Snapshot & Start Node

```bash
celestia-appd tendermint unsafe-reset-all --home $HOME/.celestia-app

# Download and extract snapshot
curl https://server-1.itrocket.net/mainnet/celestia/celestia_2026-06-03_11368140_snap.tar.lz4 | lz4 -dc - | tar -xf - -C $HOME/.celestia-app

# Start Node
sudo systemctl restart celestia-appd && sudo journalctl -u celestia-appd -fo cat

```

---

## 📊 Monitoring & Synchronization Status

Run this script to monitor your block height gap with the live network stream.

```bash
rpc_port=$(grep -m 1 -oP '^laddr = "\K[^"]+' "$HOME/.celestia-app/config/config.toml" | cut -d ':' -f 3)
while true; do
  local_height=$(curl -s localhost:$rpc_port/status | jq -r '.result.sync_info.latest_block_height')
  network_height=$(curl -s https://celestia-mainnet-rpc.itrocket.net/status | jq -r '.result.sync_info.latest_block_height')
  
  if ! [[ "$local_height" =~ ^[0-9]+$ ]] || ! [[ "$network_height" =~ ^[0-9]+$ ]]; then
    echo -e "\033[1;31mError: Invalid height data. Retrying...\033[0m"
    sleep 5
    continue
  fi
  
  blocks_left=$((network_height - local_height))
  echo -e "\033[1;33mNode Height:\033[1;34m $local_height\033[0m \033[1;33m| Network Height:\033[1;36m $network_height\033[0m \033[1;33m| Blocks Left:\033[1;31m $blocks_left\033[0m"
  sleep 5
done

```

---

## 🔑 Wallet & Validator Setup

### Wallet Management

```bash
# Create wallet
celestia-appd keys add $WALLET

# Recover wallet
celestia-appd keys add $WALLET --recover

```

Save the keys locally:

```bash
WALLET_ADDRESS=$(celestia-appd keys show $WALLET -a)
VALOPER_ADDRESS=$(celestia-appd keys show $WALLET --bech val -a)
echo "export WALLET_ADDRESS="$WALLET_ADDRESS >> $HOME/.bash_profile
echo "export VALOPER_ADDRESS="$VALOPER_ADDRESS >> $HOME/.bash_profile
source $HOME/.bash_profile

```

### Create Validator

Once your sync script reports `Blocks Left: 0`, verify balances and run your declaration tx:

```bash
celestia-appd query bank balances $WALLET_ADDRESS 

celestia-appd tx staking create-validator \
--amount 1000000utia \
--from $WALLET \
--commission-rate 0.2 \
--commission-max-rate 0.2 \
--commission-max-change-rate 0.01 \
--min-self-delegation 1 \
--pubkey $(celestia-appd tendermint show-validator) \
--moniker $MONIKER \
--identity "" \
--website "" \
--details "" \
--chain-id celestia \
--gas 300000 --fees 2000utia \
-y

```

---

## 🗑 Uninstall Node

```bash
sudo systemctl stop celestia-appd
sudo systemctl disable celestia-appd
sudo rm -rf /etc/systemd/system/celestia-appd.service
sudo rm /usr/local/bin/celestia-appd
sudo rm -rf $HOME/.celestia-app
sed -i "/CELESTIA_/d" $HOME/.bash_profile

```
