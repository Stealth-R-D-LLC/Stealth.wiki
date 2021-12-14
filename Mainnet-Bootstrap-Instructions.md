This page has instructions for bootstrapping a mainnet daemon. Below these instructions is specific information about the bootstrap file itself.

## tl;dr

* **direct download**: https://tinyurl.com/xst-bootstrap
* **height**: 6,841,500
* **block time**: Mon Dec 13 09:23:52 2021 UTC

## Instructions

### 1. Stop the daemon

* `StealthCoind stop`

### 2. Download the bootstrap and unpack it, issuing the following commands one-by-one (ensure to copy the full line):

```
cd
BOOTSTRAP_ID=0B8rWObF4xz1YRzd1VVNXM0JrWEE
wget --load-cookies /tmp/cookies.txt "https://docs.google.com/uc?export=download&confirm=$(wget --quiet --save-cookies /tmp/cookies.txt --keep-session-cookies --no-check-certificate 'https://docs.google.com/uc?export=download&id='${BOOTSTRAP_ID} -O- | sed -rn 's/.*confirm=([0-9A-Za-z_]+).*/\1\n/p')&id=${BOOTSTRAP_ID}" -O xst-bootstrap.7z && rm -rf /tmp/cookies.txt
cd ~/.StealthCoin
7z x ~/xst-bootstrap.7z
```

### 3. While you are in your `.StealthCoin` directory, delete old blockchain files:

* `rm -rf blk0001.dat database db.log debug.log txleveldb StealthCoin.pid`

### 4. Start the daemon

* `StealthCoind`

## Specific Info

### Latest Bootstrap Info

* **block hash**: `1b8112c5844df056a6d3d4bade66a3cfdf49f037d13594726ad5058662175cbc`
* **md5**: `353f17b8c76a93614a247c250c2fa729`
* **sha256**: `523b5167d5ac8b04f9c102d70f3985b021efabafcc70ec47c236a67a4058df7c`

### Manual Download

The bootstrap can be downloaded manually using https://tinyurl.com/xst-bootstrap

If you want to make your own bootstrap, the linearized hash list corresponding to this bootstrap is at https://tinyurl.com/xst-hashlist (md5: `25aea4d435ed8fee27f2f824a9d331d1`).