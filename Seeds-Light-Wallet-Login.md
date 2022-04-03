## Login on EOS

- We currently use Anchor login, which uses UAL, Anchor-Link and ESR to create persistent sessions between a wallet and the website
- UAL is an EOS standard which is not used by anyone except Anchor. The other wallets that initially implemented UAL are no longer maintained, or they are developer tools that are not suitable for end users. 
- A new standard is under development as yet to be defined
- Anchor has one issue where it keeps losing sessions. There is no solution for this as of right now.
- Another issue with the Anchor protocol is that it is very complex, using UAL (universal authenticator library), anchor-link, anchor-ual, greymass/eosio, and ual-plainjs-renderer for display - these packages constitute a huge amount of code. All to be mirrored on a native wallet client as well. 

- Look at WalletConnect
https://medium.com/walletconnect/walletconnect-raises-11m-to-build-out-the-messaging-layer-for-web3-740a185bf861
## Preliminary proposal for UAL or new connector 

I was thinking about the minimum viable connector client

In reality, all this needs to do is

Web ---> QR codes / URL move data to ----> Wallet, and 

Wallet ---> URL callbacks move data to  ----> web app

That should be the entire spec. 

The web UX is a big part, I think it's mostly already done with the existing UAL UX code though. 

We want a secure decentralized way to communicate. 

We have Telos - a secure, decentralized way to communicate that is near-free to use. 

So we have login - that's good as it is with UAL, simple callback with signature

And sending transactions and receiving results, which could be done via the Telos blockchain, encoded transactions can be put on chain there directly, or indirectly via IPFS links, once executed these transactions can then be deleted from RAM again. 

The same way multisig contracts work. 

The wallet can have a listener to the chain that catches transactions that it should be signing, which creates push notifications in the wallet. The wallet can also poll on the contract to see if there's anything to sign for it. 

This is super easy thanks to Telos speed and affordability. 

That back and forth mechanism is basically using Telos as a backend and it can be used for all other chains too, so you can just put your EOS transaction data there too, the chain just temporarily stores the data; or if the data is too big the chain stores an IPFS hash which can then be resolved by the wallet. 

The data from the web end of it can also be signed by a one time key to make sure nobody can hijack the session. Or a secret can be encrypted with the public key of the signer and handed over at login time, a session token of sorts. To make sure nobody else can inject transactions, only the web app that was logged into can send transactions.

### Concerns
On chain requires signatures, therefore we'd need a backend to sign transactions on chain. Therefore it would be less decentralized once again. 

In reality we don't really save anything by moving transactions on chain as we need a backend server to do so. 