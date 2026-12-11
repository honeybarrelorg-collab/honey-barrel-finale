# Honey-Barrel

Honey-Barrel is an intraday market and watchlist analysis agent (originally created by **[Marcin Bednarski](https://github.com/git-mb001)** and **[Jakub Bartnik](https://github.com/jakubbartnik)**) that evaluates intraday price fluctuations using a locally running Ollama model.

## Installation Guide

Default user **`me`** was used originally for scripts default to `/home/me/git-repo/honey-barrel-finale/workspace`. If you use a different directory layout, keep your paths and environment variables consistent across scripts and cron jobs.

### Base OS & User Setup

1. Install Debian and while asked to create the new user, create a user named -> `me`.
 
Finish the installation and reboot the machine.
    
2. Add user `me` to sudoers.
If you are using a minimal installation, you will need to install sudo and add `me` to sudoers, if you decided to install base system instead you can skip this and jump to the next step.

```bash
su -c "apt update && apt install -y sudo && /usr/sbin/usermod -aG sudo me"
```

*LOGOUT OF YOUR SESSION AND LOGIN AGAIN*

### Install Ollama LLM

3. Install propietary Nvidia drivers: Because most Nvidia drivers are proprietary it is a good practice to have them ready before installing Ollama..

```bash
sudo sed -i 's/trixie main non-free-firmware/trixie main contrib non-free non-free-firmware/g' /etc/apt/sources.list
```

Make sure the command has added *contrib* and *non-free* to trixie main:

```bash
cat /etc/apt/sources.list.d/debian.sources /etc/apt/sources.list 2>/dev/null
```
Update your sources and install the Linux headers and download the nvidia driver:

```bash
sudo apt update && sudo apt install -y linux-headers-$(uname -r)
sudo apt install nvidia-driver
```
Now you have to reboot to load the new driver

```bash
sudo reboot
```

4. Install Ollama using curl:

```bash
sudo apt install -y curl && curl -fsSL https://ollama.com/install.sh | sh
```

At the end of the installation you should see something like *NVIDIA or AMD GPU ready*, otherwise a *WARNING* will be shown.

5. Download the following model and run a test query.  

```bash
ollama pull batiai/gemma4-e4b:q4
ollama list
ollama run batiai/gemma4-e4b:q4 "Sharing is caring. Reply in one short sentence."
ollama ps
```

You should see **100% GPU**, otherwise make sure your drivers are installed and Ollama detects your graphics card.

```
me@debian:~/git-repo/honey-barrel-finale$ ollama ps
NAME                    ID              SIZE      PROCESSOR    CONTEXT    RUNNER      UNTIL              
batiai/gemma4-e4b:q4    d682bf87e3a3    3.3 GB    100% GPU     131072     llamacpp    4 minutes from now
```

---
## Low Memory GPU Users: ##
If your GPU has 6GB of VRAM the model probably wont run 100% on GPU, edit ollama service with the following command:

```bash
sudo systemctl edit ollama.service
```

Enter the following lines:

```
[Service]
Environment="OLLAMA_FLASH_ATTENTION=1"
Environment="OLLAMA_KV_CACHE_TYPE=q4_0"
```

Now lower your context to 64k with the following model file:

```bash
cat << 'EOF' > modelfile.gemma4-64k
FROM batiai/gemma4-e4b:q4
PARAMETER num_ctx 65536
PARAMETER temperature 0.7
EOF
```

Now apply the changes and run another test

```bash
ollama create gemma4-e4b-gpu:latest -f modelfile.gemma4-64k
ollama run gemma4-e4b-gpu:latest "Sharing is caring. Reply in one short sentence."
ollama ps
```
Check the PROCESSOR column to confirm it shows 100% GPU rather than a split between CPU and GPU.


### Install Javascript package manager 

6. Install npm

```bash
sudo apt install -y npm
```

### Install Docker Engine

7. Set up Docker apt repository.

```bash
# Add Docker's official GPG key:
sudo apt update && sudo apt install -y ca-certificates curl
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/debian/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc

# Add the repository to Apt sources:
sudo tee /etc/apt/sources.list.d/docker.sources <<EOF
Types: deb
URIs: https://download.docker.com/linux/debian
Suites: $(. /etc/os-release && echo "$VERSION_CODENAME")
Components: stable
Architectures: $(dpkg --print-architecture)
Signed-By: /etc/apt/keyrings/docker.asc
EOF

sudo apt update
```

8. Install Docker components

```bash
sudo apt install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```

Please visit the official Docker site if you need more information: [https://docs.docker.com/engine/install/debian/](https://docs.docker.com/engine/install/debian/)

9. Add user `me` to `docker` group, and confirm Docker is available for `me` user:

```bash
sudo usermod -aG docker me
```

*LOGOUT OF YOUR SESSION AND LOGIN AGAIN*

Check docker with `me` user:

```bash
docker ps
docker buildx ls
docker compose version
```

The results should look like this:

```
CONTAINER ID   IMAGE     COMMAND   CREATED   STATUS    PORTS     NAMES
NAME/NODE     DRIVER/ENDPOINT   STATUS    BUILDKIT   PLATFORMS
default*      docker
 \_ default    \_ default       running   v0.31.2    linux/amd64 (+3)
Docker Compose version v5.3.1
```

### Download Honey-Barrel and setup the environment ###

10. Download Honey-Barrel using git:

```bash
sudo apt install -y git
mkdir -p ~/git-repo
cd ~/git-repo && git clone https://github.com/cidfadon/honey-barrel-finale.git
```

11. Setup folder permission and variables:    

```bash
export USER=me
export HOMEDIR=/home/me
export WORKSPACE=/home/me/git-repo/honey-barrel-finale/workspace
chown $USER:$USER -R $WORKSPACE $WORKSPACE/* 
chmod +x $WORKSPACE/scripts/*.sh
```

This step ensures that you have the appropriate permissions within your workspace.

12. Copy env.example into /workspace/.env :
    
```bash
cd $WORKSPACE
cp /home/me/git-repo/honey-barrel-finale/env.example /home/me/git-repo/honey-barrel-finale/workspace/.env 
```

Edit your new .env file with your details:

```
# You can leave this one empty
GITHUB_TOKEN=

# Visit https://app.alpaca.markets/ and sign up to get the following information
ALPACA_API_KEY_ID=your_alpaca_key
ALPACA_API_SECRET_KEY=your_alpaca_secret

# --- Ollama & Node configuration
ENABLE_GPU=true
OLLAMA_BASE_IP=your.local.ip.address
OLLAMA_BASE_URL=http://your.local.ip.address:11434
OLLAMA_MODEL=

# --- Alpaca configuration
ALPACA_MODE=paper                   # Set to "paper" for paper trading, "live" for live trading
MAX_ORDERS_PER_DAY=2000             # Maximum number of orders to place per day (to avoid hitting API limits)
MAX_NOTIONAL_USD=1500.0             # Maximum TOTAL (aggregate) BUY notional across ALL orders/tickers per day. With many per-ticker cron jobs, keep this comfortably above what you expect to spend in a day, or a single early trade can 403-block every other ticker's job for the rest of the day.
MAX_NOTIONAL_PER_ORDER_USD=200.0    # Maximum notional value of a SINGLE order (independent from MAX_NOTIONAL_USD above). Keep this small relative to account size/live trading (e.g. <= your MAX_NOTIONAL_PER_SYMBOL_USD sizing policy below) so no one order can consume your whole daily/account budget.
AUTO_EXECUTE=false                  # Set to true to automatically execute trades based on the investment analyst's recommendations. Set to false to only generate reports without executing trades.
BUY_CONFIDENCE_THRESHOLD=0.70       # Minimum confidence level required to execute a buy order (e.g., 0.60 = 60% confidence)
SELL_CONFIDENCE_THRESHOLD=0.55      # Minimum confidence level required to execute a sell order (e.g., 0.60 = 60% confidence)
BASE_NOTIONAL_PER_TRADE_USD=15      # Base notional value per trade in USD (e.g., 25 = $25 per trade)
MAX_NOTIONAL_PER_SYMBOL_USD=80.0    # Maximum notional value per symbol in USD (e.g., 100 = $100 per symbol)
MIN_TRADE_QTY=0.05                  # Minimum quantity per trade
QTY_STEP=0.01                       # Step size for trade quantities 

# --- Investment Analyst (ML + Feature Engineering) ---
LOOKBACK_DAYS=60            # Number of days to look back for historical data when generating features and training models
MODEL_ALGORITHM=xgboost     # Machine learning algorithm to use for the investment analyst
TRAIN_TEST_SPLIT=0.8        # Proportion of data to use for training vs testing (0.8 = 80% train, 0.20 test)
MIN_DATA_POINTS=40          # Minimum number of data points required to train a model for a given stock

# Technical indicators
TECH_SMA_MID_WINDOW=10      # Number of days for the short-term simple moving average
TECH_SMA_LONG_WINDOW=30     # Number of days for the long-term simple moving average
TECH_RSI_PERIOD=7           # Number of days for the relative strength index
TECH_MACD_FAST=8            # Fast period for the MACD
TECH_MACD_SLOW=21           # Slow period for the MACD
TECH_MACD_SIGNAL=5          # Signal period for the MACD
TECH_BB_STD_MULTIPLIER=2.0  # Standard deviation multiplier for Bollinger Bands 

# Labeling / decision thresholds
LABEL_PREDICTION_DAYS=1     # Number of days ahead to predict for labeling (1 = next day)
LABEL_BUY_THRESHOLD=0.03    # Minimum predicted return for a "buy" label (e.g., 0.02 = 2% increase)
LABEL_SELL_THRESHOLD=-0.03  # Minimum predicted return for a "sell" label (e.g., -0.02 = -2% decrease)

# Optional fundamental features
FEATURE_INCLUDE_PE_RATIO=true           # Include Price-to-Earnings ratio as a feature
FEATURE_INCLUDE_DIVIDEND_YIELD=true     # Include Dividend Yield as a feature

# Giscus Configuration
# To activate, get IDs from giscus.app and set these environment variables:
VITE_GISCUS_REPO=HoneyBarrel-org/honey-barrel
VITE_GISCUS_REPO_ID=
VITE_GISCUS_CATEGORY=General
VITE_GISCUS_CATEGORY_ID=

#admin/admin OPENCLAW by default
OPENCLAW_SECRET=admin
```

---
**NOTE:**
Make sure the Ollama model you have is the same you used when you got 100% GPU. If you want to know the model just type:

```bash
ollama list
```

Expect a response like this:

```
NAME                    ID              SIZE      MODIFIED
gemma4-e4b-gpu:latest   6b610050c560    5.3 GB    23 hours ago    
batiai/gemma4-e4b:q4    d682bf87e3a3    5.3 GB    36 minutes ago
```

The model ``batiai/gemma4-e4b:q4`` is the default one you download from Ollama first run, and ``gemma4-e4b-gpu:latest`` is the one you create with the modelfile if you changed the context. Copy and paste the *NAME* you get into your `.env` file.

## Starting the stack ##

13. First create these external volumes for Docker:

```bash
docker volume create honey-barrel-stack_hermes_opt
docker volume create honey-barrel-stack_hermes_data
```

14. DNS Good practice:
    
Before bringing up the stack, it is good practice to configure explicit public DNS servers in Docker's daemon configuration (`/etc/docker/daemon.json`). By default, Docker inherits DNS settings from the host, which can cause intermittent or failed domain resolution (`Temporary failure in name resolution`) inside containers when the host uses local LAN DNS servers, filtering resolvers, or slow ISP nameservers.

Setting reliable upstream DNS servers up front prevents external API connection issues (such as `502 Bad Gateway` errors when querying market or broker endpoints):

```bash
sudo mkdir -p /etc/docker
echo '{"dns": ["1.1.1.1", "8.8.8.8"]}' | sudo tee /etc/docker/daemon.json
sudo systemctl restart docker
```

15. Lets create the a full stack with the following coommand:

```bash
cd ~/git-repo/honey-barrel-finale/workspace/scripts
./full_stack_recompose.sh
```

While asked, you always say `Y`. As a result you should see something like this at the end:

```
[+] build 6/6
 OK Image honey-barrel-stack-alpaca-mcp             Built    101.7s
 OK Image honey-barrel-stack-investment-analyst-api Built    101.7s
 OK Image honey-barrel-stack-hermes                 Built    101.7s
 OK Image honey-barrel-stack-mcp-toolbox            Built    101.7s
 OK Image honey-barrel-stack-stdio-terminal         Built    101.7s
 OK Image honey-barrel-stack-workspace-mcp          Built    101.7s
Do you wish to recreate containers even if their configuration haven't changed? [Y/N] Y

Continue with "recreate" option..
[+] up 10/10
 OK Network honey-barrel-stack_backend-net  Created    0.0s
 OK Network honey-barrel-stack_frontend-net Created    0.0s
 OK Network honey-barrel-stack_mcp-net      Created    0.0s
 OK Container alpaca-mcp                    Started   18.3s
 OK Container workspace                     Started   18.3s
 OK Container investment-analyst-api        Started   18.3s
 OK Container workspace-mcp                 Started   18.4s
 OK Container stdio-terminal                Started   18.3s
 OK Container mcp-toolbox                   Started   15.6s
 OK Container hermes                        Started
```
---
**HEADLESS LINUX:**
If you are running a headless version of Debian you cannot enter GUI locally, and you need to specify the following for Hermes to respond external queries:

Confirm which port hermes is responding:

```bash
grep -n -C 5 "18001" ~/git-repo/honey-barrel/workspace/docker-compose.yml
```

You should see something like this:

```
me@debian:~/git-repo/honey-barrel/workspace/scripts$ grep -n -C 5 "18001" ~/git-repo/honey-barrel/workspace/docker-compose.yml
242-      - backend-net
243-      - frontend-net          # so openclaw can reach it
244-
245-    ports:
246-      # Bound to loopback only — for direct API access and debugging.
247:      - "127.0.0.1:18001:8001"
248-
249-    healthcheck:
250-      test: ["CMD", "curl", "-fsS", "http://localhost:8001/health"]
251-      interval: 15s
252-      timeout: 5s
```

Change ``127.0.0.1`` for ``0.0.0.0`` and check again:

```bash
cd ~/git-repo/honey-barrel/workspace && sed -i 's/"127\.0\.0\.1:18001:8001"/"0.0.0.0:18001:8001"/' docker-compose.yml
grep -n -C 5 "18001" ~/git-repo/honey-barrel/workspace/docker-compose.yml
```

**WARNING** Now you should be able to get into the GUI from any other workstation using http://your.local.ip.address:18001/ui/ **if you share your private LAN with others DON'T DO THIS!**

Apply the changes:

```bash
docker compose up -d
ss -tlnp | grep 18001
```

---
**WORKAROUND:**
If you share your LAN with others, you might want to keep your frontend local and prevent others to access your investments. You can create a tunnel on your client instead **not on the Honey-Barrel server** by running the following command:

```bash
ssh -N -L 8080:127.0.0.1:18001 me@your.honey-barrel.ip.address
```

A middle ground solution is to install socat and redirect the whole traffic to an specific machine, so you can send it to a tablet and do not have to mess with console on smart devices, but the trade-off is **data will be sent in plain text** so anyone listening will see your packages.

```bash
sudo apt install -y socat
socat TCP-LISTEN:8080,bind=your.server.ip.address,range=your.client.ip.address/32,fork,reuseaddr TCP:127.0.0.1:18001
```

16. Finally we will create the MCP servers as follows:

```bash
docker compose exec hermes hermes mcp add analyst --url http://investment-analyst-api:8001/mcp
docker compose exec hermes hermes mcp add workspace --url http://workspace-mcp:3001/mcp
docker compose exec hermes hermes mcp add alpaca --url http://alpaca-mcp:3001/mcp
docker compose exec hermes hermes mcp add terminal --url http://stdio-terminal:3002/mcp
```

While connecting the servers, you have to answer first ``n`` for authentication, and then ``y`` to enable all the tools:

```
Connecting to http://investment-analyst-api:8001/mcp
Does this server require authentication? [Y/n]: n
Enable all 9 tools? [Y/n/select]: y

Does this server require authentication? [Y/n]: n
Enable all 6 tools? [Y/n/select]: y

Connecting to http://alpaca-mcp:3001/mcp
Does this server require authentication? [Y/n]: n
Enable all 12 tools? [Y/n/select]: Y

Connecting to http://stdio-terminal:3002/mcp
Does this server require authentication? [Y/n]: n
Enable all 1 tools? [Y/n/select]: y
```

---
**Note:** If you already started the containers before applying the DNS change, restarting the Docker daemon (``sudo systemctl restart docker``) will automatically recreate the network configuration for containers with restart policies enabled (or you can run ``docker compose up -d --force-recreate``).

## Last step: Enable crons ##

I have created a simple script to randomize the tickers order and run sequentially the list named ``run_watchlist_sequential.sh`` you can create with the following command :

```bash
cat << 'EOF' > /home/me/git-repo/honey-barrel-finale/workspace/scripts/run_watchlist_sequential.sh
#!/usr/bin/env bash
set -euo pipefail

RAW_TICKERS=(
AAL AAPL ACHR AFRM ALAB AMBA AMD AMZN APLD ASTH
BIVI BLD BTDR CAN CHPT CIFR CLSK COHR CORZ CRDOC
CRSP CVNA DMRA ELF ESTC GHRS GOOGL HE HIMS HOOD
HUT IOVA IREN JOBY KEEL LITE MARA MRNA MSFT NVDA
ONDS OPEN PATH PLUG PRDO RIOT RUN SMCI SNAP SOFI
SOUN TGTX TSLA UPST WULF
)

mapfile -t TICKERS < <(printf '%s\n' "${RAW_TICKERS[@]}" | shuf)

for ticker in "${TICKERS[@]}"; do
  LOCK_WAIT_SECONDS=300 \
  MAX_PARAREL_CRONTASKS_RUN=1 \
  WATCHLIST_TICKERS="$ticker" \
  HERMES_MCP_BOOTSTRAP_STRICT=false \
  DISABLE_TERMINAL_MCP_FOR_RUN=false \
  HERMES_PERSISTENT_READY_WARMUP=false \
  TIMEOUT_RETEST_ATTEMPTS=0 \
  RUN_TIMEOUT_SECONDS=1500 \
  DIRECT_ALPACA_FALLBACK_ON_SKILL_FAILURE=true \
  DIRECT_ALPACA_ONLY_MODE=false \
  /home/me/git-repo/honey-barrel-finale/workspace/scripts/daily_investment_watchlist_report_generator.sh --run-now \
  >> "/home/me/git-repo/honey-barrel-finale/workspace/reports/.cron_state/cron_${ticker}.log" 2>&1 || true
done
EOF
chmod +x /home/me/git-repo/honey-barrel-finale/workspace/scripts/run_watchlist_sequential.sh
```

Make sure the script is in the ``scripts`` folder and add it to your crontab to run it when NASDAQ opens:

17. Copy/paste into a `crontab_me_start.bak` file:

```
CRON_TZ=Europe/Dublin

30 14,18 * * 1-5 /usr/bin/flock -n /tmp/honey_barrel_sequential.lock /home/me/git-repo/honey-barrel-finale/workspace/scripts/run_watchlist_sequential.sh >> /home/me/git-repo/honey-barrel-finale/workspace/reports/.cron_state/cron_master.log 2>&1

0  21    * * 1-5 /bin/bash -c 'pkill -TERM -f "run_watchlist_sequential.sh" || true; sleep 2; pkill -KILL -f "run_watchlist_sequential.sh" 2>/dev/null || true; rm -f /tmp/honey_barrel_sequential.lock' >> /home/me/git-repo/honey-barrel-finale/workspace/reports/.cron_state/cron_master.log 2>&1
```

Copy file to `/home/me/git-repo/honey-barrel-finale` and execute this to make it your crontab:

```bash
crontab crontab_me_start.bak
```

You are Done! Welcome onboard.











