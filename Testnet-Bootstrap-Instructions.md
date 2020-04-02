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

* height: 2,077,000
* created: 2020 Apr  2 00:33 GMT
* md5: 162828247f3997f8c6f81db4990ccaaf
* sha256: b50f62d6c36d7bd60c3bed7128ef500b59f3c3f4e62c6f1c137263594a4ef86c

### Manual Download

The bootstrap can be downloaded manually using https://tinyurl.com/xst-test-bootstrap

If you want to make your own bootstrap, the linearized hash list corresponding to this bootstrap is at https://tinyurl.com/xst-test-hashlist (md5: 6c772fe2f1025cc933eee3e3b1a0b0b8).