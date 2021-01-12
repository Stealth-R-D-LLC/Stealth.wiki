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

* **height**: 3,746,000
* **block time**: Tue Jan 12 12:51:49 2021 UTC
* **md5**: aa3ff5a8d51977261be010b043552146
* **sha256**: a41a0ff87627b025a629e3f54f977dde856a7c0c676e942506d6add8c36a70c9

### Manual Download

The bootstrap can be downloaded manually using https://tinyurl.com/xst-test-bootstrap

If you want to make your own bootstrap, the linearized hash list corresponding to this bootstrap is at https://tinyurl.com/xst-test-hashlist (md5: 3b2fa55f3ef538858dea44e9ce901ce9).