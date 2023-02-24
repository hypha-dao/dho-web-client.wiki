# Account Creator Service 2.0

## Overview

Account creator is a flexible way of creating blockchain accounts using secret codes. 

It can be used in different ways:
- For the Hypha DAO to create new accounts in the Hypha Wallet
- For members of any DAO to invite additional members with invite link
- For onboarding into the Hypha DAO ecosystem
- For anyone else wanting to create accounts

It will initially work on Telos and EOS chains.

It will provide a standard REST API with no vendor lock-in. 

## Implementation 

### Definitions
secret code: The secret, a random String

hashed secret: sha256 of secret

account name: valid EOSIO account name


### Endpoints

- POST add_code (protected)
{ 
    code: <sha256 of secret>,
}
Headers:
Authorization: apikey <api_key>

Authorized services can use this to add a code to the backend.
Request must have a valid API key, or 

responses:
200 - OK - success returns transaction hash { tx_id: ... }
400 - Bad Request - reason: invalid api key
400 - Bad Request - reason: invalid code

- POST create_account (public) 

body:
{ 
    code: <secret>,
    accountname: <valid EOSIO account name>,
    public_key: <valid EOSIO public key>
}

result: 
200 - OK - success returns transaction hash { tx_id: ... }
404 - Code does not exist
400 - Bad Request - reason: invalid account name
400 - Bad Request - reason: account name not available
400 - Bad Request - reason: invalid key format
400 - Bad Request - reason: invalid json body

- POST add_key (protected)
* can only be called from localhost
{ 
    api_key: <api key> 
}
200 - OK - success returns
400 - Bad Request - reason: invalid api key

- DELETE delete_key (protected)
* can only be called from localhost
{ 
    api_key: <api key> 
}
200 - OK - success returns
404 - Key not found
