This page has instructions for bootstrapping a testnet daemon. Below the instructions is specific information about the bootstrap file itself.

## Instructions

### 1. Stop the daemon

* `StealthCoind stop`

### 2. Download the bootstrap and unpack it, issuing the following commands one-by-one (ensure to copy the full line):

* `BOOTSTRAP_ID=1Uo1DtwfvNnAQ89tAPRDFWWVuXLMkx6MD`
* `cd ~/.StealthCoin/testnet`
* `wget --load-cookies /tmp/cookies.txt "https://docs.google.com/uc?export=download&confirm=$(wget --quiet --save-cookies /tmp/cookies.txt --keep-session-cookies --no-check-certificate 'https://docs.google.com/uc?export=download&id='${BOOTSTRAP_ID} -O- | sed -rn 's/.*confirm=([0-9A-Za-z_]+).*/\1\n/p')&id=${BOOTSTRAP_ID}" -O stealth-testnet-bootstrap.tar && rm -rf /tmp/cookies.txt`
* `tar xvf stealth-testnet-bootstrap.tar`

Note that the bootstrap can be downloaded manually using https://tinyurl.com/xst-test-bootstrap

### 3. While you are in your `.StealthCoin/testnet` directory, delete old blockchain files:

* `rm -rf blk0001.dat database db.log debug.log txleveldb StealthCoin.pid`

### 4. Start the daemon

* `StealthCoind`

## Specific Info

### Latest Bootstrap Info

* height: 1,745,500
* created: 2020 Feb 11 01:03
* md5: 4d31f99887023ded4b1b7fc041a41bb6
* sha256: 37da453ebed15ebad737d037f7e060a3e9620d7a1fc5a922dddc809e10253560

### Manual Download

The bootstrap can be downloaded manually using https://tinyurl.com/xst-test-bootstrap

If you want to make your own bootstrap, the linearized hashlist corresponding to this bootstrap is at https://tinyurl.com/xst-test-hashlist (md5: 9d7d7b050e99aef5752b1f11b88449d5).