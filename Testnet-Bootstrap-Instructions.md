This page has instructions for bootstrapping a testnet daemon. Below the instructions is specific information about the bootstrap file itself.

## Instructions

### 1. Stop the daemon

* `StealthCoind stop`

### 2. Download the bootstrap and unpack it, issuing the following commands one-by-one (ensure to copy the full line):

* `BOOTSTRAP_ID=1Uo1DtwfvNnAQ89tAPRDFWWVuXLMkx6MD`
* `cd ~/.StealthCoin/testnet`
* `wget --load-cookies /tmp/cookies.txt "https://docs.google.com/uc?export=download&confirm=$(wget --quiet --save-cookies /tmp/cookies.txt --keep-session-cookies --no-check-certificate 'https://docs.google.com/uc?export=download&id='${BOOTSTRAP_ID} -O- | sed -rn 's/.*confirm=([0-9A-Za-z_]+).*/\1\n/p')&id=${BOOTSTRAP_ID}" -O stealth-testnet-bootstrap.7z && rm -rf /tmp/cookies.txt`
* `7z x stealth-testnet-bootstrap.7z`

### 3. While you are in your `.StealthCoin/testnet` directory, delete old blockchain files:

* `rm -rf blk0001.dat database db.log debug.log txleveldb StealthCoin.pid`

### 4. Start the daemon

* `StealthCoind`

## Specific Info

### Latest Bootstrap Info

* **height**: 2,335,300
* **block time**: Mon Jun 15 05:22:29 2020 UTC
* **md5**: d5368d9ab6118eae3366c6d84d3b92ac
* **sha256**: a8f6ba76c5b5743ee95172a5f0dcfcffb6018a19ddd69193abde2204a310e525

### Manual Download

The bootstrap can be downloaded manually using https://tinyurl.com/xst-test-bootstrap

If you want to make your own bootstrap, the linearized hash list corresponding to this bootstrap is at https://tinyurl.com/xst-test-hashlist (md5: 208a8f19963c1c797b98276437b508b1).