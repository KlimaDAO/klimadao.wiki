# Developing with Testnet
## Prepare Wallet
When using Carbonmark locally with Testnet, you will need to get the corresponding tokens which work with the carbonmark contract on Mumbai.

### C3 tokens 

- `"0xa1c1cCD8C61FeC141AAed6B279Fa4400b68101d4"` See on [Mumbai](https://mumbai.polygonscan.com/token/0xa1c1cCD8C61FeC141AAed6B279Fa4400b68101d4)
- `"0xE5d7FEbFf7d73C5a5AfA97047C7863Cd1f6D0748"` See on [Mumbai](https://mumbai.polygonscan.com/token/0xE5d7FEbFf7d73C5a5AfA97047C7863Cd1f6D0748)
- => Ask a backend dev to get those tokens!

### Matics
Get Matic on Mumbai:
- https://faucet.polygon.technology/

### USDCs

Get the correct USDCs on Mumbai which work with Carbonmark Testnet:
- https://mumbai.polygonscan.com/address/0x284A5F4d90a49F7eb21C055eA3C824603314B1E7#writeContract
- connect your wallet
- Use the "mint" function

## Prepare Localhost
✅ With your prepared tokens you can now run localhost with `npm run dev-carbonmark` and connect your wallet with Mumbai during development.

#### **Change localhost to Mainnet:**
In case you want to develop with Mainnet:
In the file `carbonmark/lib/constants.ts` change the `DEFAULT_NETWORK` to `"mainnet"`
=> see the lines [here](https://github.com/KlimaDAO/klimadao/blob/staging/carbonmark/lib/constants.ts#L61)

---

# API and Subgraphs

The frontend renders each page with the data retrieved from the backend API.
When you encounter problems, you might want to check the API endpoints directly to compare the data the frontend renders with the ones the backends creates.

## API endpoints:
- Mainnet: https://api.carbonmark.com/api/
- Testnet: https://staging-api.carbonmark.com/api
- Docs: https://api.carbonmark.com/documentation/static/index.html (might be not up-to-date 😞)


**Projects:** 
- https://api.carbonmark.com/api/projects 
- **Frontend Result: =>** https://www.carbonmark.com/projects

**Single Project:** 
- `https://api.carbonmark.com/api/projects/<KEY-VINTAGE>` e.g. https://api.carbonmark.com/api/projects/VCS-191-2008
- **Frontend Result: =>** https://www.carbonmark.com/projects/VCS-191-2008

**Categories:** 
- https://api.carbonmark.com/api/categories
- => relevant for the project filters on https://www.carbonmark.com/projects

**Countries:** 
- https://api.carbonmark.com/api/countries
- => relevant for the project filters on https://www.carbonmark.com/projects

**Vintages:** 
- https://api.carbonmark.com/api/vintages
- => relevant for the project filters on https://www.carbonmark.com/projects

**Purchases:** 
- `https://api.carbonmark.com/api/purchases/<HASH>` e.g. https://api.carbonmark.com/api/purchases/0x7ae9d478700a792f644d05b73f649d9d83393978bcc2d0fa0b44031bab414315
- **Frontend Result: =>** https://www.carbonmark.com/purchases/0x7ae9d478700a792f644d05b73f649d9d83393978bcc2d0fa0b44031bab414315

**User (address):** 
- `https://api.carbonmark.com/api/users/<ADDRESS>?type=wallet` e.g. https://api.carbonmark.com/api/users/0x39497D2458f92D099cF477cb05b2CF3Ca472DEE0?type=wallet
- **Frontend Result: =>** https://www.carbonmark.com/users/0x39497D2458f92D099cF477cb05b2CF3Ca472DEE0 (redirect to URL with handle if a registered Carbonmark user)

**User (handle):** 
- `https://api.carbonmark.com/api/users/<HANDLE>?type=handle` e.g. https://api.carbonmark.com/api/users/pixel?type=handle
- **Frontend Result: =>** https://www.carbonmark.com/users/pixel

## Subgraphs:

The backend API collects the data for the carbonmark projects and users from several subgraphs.

### Mainnet
**Cabonmark Subgraph**
* https://api.thegraph.com/subgraphs/name/najada/marketplace-matic

**Subgraphs Carbonmark Backend uses:**
* https://api.thegraph.com/subgraphs/name/cujowolf/klima-refi-current-holdings
* https://api.thegraph.com/subgraphs/name/klimadao/klimadao-pairs
* https://api.thegraph.com/subgraphs/name/klimadao/polygon-bridged-carbon

## Authentication:

The Carbonmark API uses Challenge Response authentication (https://en.wikipedia.org/wiki/Challenge%E2%80%93response_authentication)

The login/verify flow is as follows:

1. Users call /users/login and receives a random nonce
2. We create a sentence the following way: Sign to authenticate ownership and edit your Carbonmark profile 💚\n\nSignature nonce: ${nonce}
3. Users sign the sentence with the private key of the user (using ethers js)
4. User sends the signature to the backend /users/login/verify endpoint
5. Backend will verify the signature by using the sentence we created on the frontend and getting as a result the address of the signer if the address of the signer is the same as the one on the body payload, we generate a JWT token and send it to the frontend


