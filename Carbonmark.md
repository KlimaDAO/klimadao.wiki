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

## Authentication

The Carbonmark API uses Challenge Response authentication (https://en.wikipedia.org/wiki/Challenge%E2%80%93response_authentication)

The login/verify flow is as follows

1. Users call /users/login and receives a random nonce
2. We create a sentence the following way: Sign to authenticate ownership and edit your Carbonmark profile 💚\n\nSignature nonce: ${nonce}
3. Users sign the sentence with the private key of the user (using ethers js)
4. User sends the signature to the backend /users/login/verify endpoint
5. Backend will verify the signature by using the sentence we created on the frontend and getting as a result the address of the signer if the address of the signer is the same as the one on the body payload, we generate a JWT token and send it to the frontend


