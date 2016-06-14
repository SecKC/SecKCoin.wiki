### ⏣SecKCoin (SKC) is a cryptocurrency developed by SecKC.
========================

## TL:DR Section
[Blockchain Explorer](https://seckcha.in/) - Explore the blockchain

In order for you to get the most out of ⏣, you need at least two things:

1. ⏣ Wallet [How to make a ⏣ Wallet](https://github.com/SecKC/SecKCoin/wiki/Wallet)

    A ⏣ wallet is a secure digital wallet used to store, send, and receive digital currency like SecKCoin (⏣). In order to use SecKCoin cryptocurrency you will need to use a cryptocurrency wallet. At this time, SecKCoin only works with our official wallet, which in most cases will need to be compiled before use. 

2. Mining software (Only needed if you intend to mine ⏣) [How to mine ⏣](https://github.com/SecKC/SecKCoin/wiki/Miner)

    In traditional fiat money systems, governments simply print more money when they need to. But in SecKCoin, ⏣ isn’t printed at all – it is discovered by mining. The very first thing you need in order to start mining coins is to obtain the mining program that is associated with SecKCoin. SecKCoin uses a mining client, which also works in conjunction with the ⏣ Wallet. Simply download the mining program, install it and you are ready for the next step.


# Choose Your Own Adventure 
I am a new user who is running a [[Windows](https://github.com/SecKC/SecKCoin/wiki/Windows_Client) / [Linux](https://github.com/SecKC/SecKCoin/wiki/Linux_Client) / [OSX](https://github.com/SecKC/SecKCoin/wiki/OSX_Client)] machine and I need a SecKCoin Wallet!

--- OR ---

I already have a functioning wallet, and I want to learn how to mine ⏣!

## CONTRIBUTORS ##
Thanks to everyone who has contributed to the development of SKC.
 * @corykennedy [The SKCfather]
 * @rixon 
 * @myung.kang
 * @0xktwo
 * @hevnsnt

![SecKC](https://raw.githubusercontent.com/SecKC/seckc.github.io/master/images/logo/SecKC_Hex_OnlyB_small.png "SecKC")
## ⏣SKC Technical Details ##
* Coin Type: Pure PoW (https://en.bitcoin.it/wiki/Proof_of_work)
* Hashing Algorithm: Scrypt (https://en.bitcoin.it/wiki/Scrypt_proof_of_work)
* Time Between Blocks (in seconds): 86
* Block Reward: 1.337
* Block Reward Halving Rate: 840,000
* Daily Block Count: 1004.65
* Coins Generated Per Day: 1337'ish (do your own math, and back off it was the closest I could get)

## ⏣Requirements ##
* Wallet supports Windows and Linux! It does work with Wine + OSX.  (I know I know, I am working on mobile clients)
* Use at your own risk. https://malwr.com/analysis/NDI1NjFiODkyMmZlNDBmNzliZDgxNDc0NzYwMTFjNjY/
* https://www.virustotal.com/en/file/baf7bd5898625db01a2b03c42ceeb0e18643b89ad07203cd3808cadcc02dbe06/analysis/1460854630/
* This software is currently detected as malware because it is "unknown" and mines cryptocurrency and is based off of "BitcoinMiner".  Since this application uses computer resources it is classififed as a potentially unwanted application (PUP).
* DO NOT USE THIS SOFTWARE ON PRODUCTION OR MISSION CRITICAL COMPUTER SYSTEMS.  SECKC (or anyone involved with this project) IS NOT RESPONSIBILE FOR ANY PROBLEMS CAUSED FROM USE OF THIS SOFTWARE.  I AM TYPING IN ALL CAPS SO YOU KNOW I AM SUPER SERIOUS GUYS!
* None of the authors, contributors, administrators, vandals, or anyone else connected with SecKC, in any way whatsoever, can be responsible for your use of this software or software contained in or linked from these repositories.

### How to I use the ⏣SKC Wallet?###
#### debian/jessie ####
In order to run the wallet, you will need to compile it yourself.  The instructions below show how to get it running on Debian/Jessie.
* sudo apt-get install build-essential libboost-all-dev libcurl4-openssl-dev git qt-sdk libminiupnpc-dev libssl-dev libdb++-dev
* git clone https://github.com/SecKC/SecKCoin.git
* tar xzvf seckcoin-fin.tar.gz
* cd seckcoin/src
* make -f makefile.unix USE_UPNP=-

#### Neo-Node Info ####
* addnode=104.154.95.66:1337
* addnode=107.178.223.6:1337


Until further notice (watch #SecKCoin slack channel) DO NOT USE the windows client, as it is deprecated at this time.  We are working to create another version. 
* Paper Wallets now available!  Thanks @hevnsnt!


## How it Works

### REBOOT CODE ###


