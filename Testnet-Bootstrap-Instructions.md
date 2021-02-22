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

* **height**: 4,100,700
* **block time**: Mon Feb 22 12:58:29 2021 UTC
* **block hash**: 78cb843b08ad92afbb45bf669caaa4cc44bcbe110d270ccf30b71fcdc19ab1c5
* **md5**: f7d276ddd16e54c43e528ba6a8cde1a2
* **sha256**: 0cb6c210942d4d31e8111b185059f292d8c9686b1a6b1a25bde8617176dfd8d3

### Manual Download

The bootstrap can be downloaded manually using https://tinyurl.com/xst-test-bootstrap

If you want to make your own bootstrap, the linearized hash list corresponding to this bootstrap is at https://tinyurl.com/xst-test-hashlist (md5: 1277f2ee6ac8e6a52c4949e14996d70c).