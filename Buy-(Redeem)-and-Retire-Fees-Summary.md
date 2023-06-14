# Overview
The fees charged on a redeem or retire transaction (either in Carbonmark or via the Retirement Aggregator) depend on the payment token, seller vs pool listings, the asset pool (for pool listings), and the number of tonnes.

Currently on Carbonmark while in beta, no additional transaction fees are being charged.

RA = Retirement Aggregator

|                                                                        | SushiSwap | Toucan | C3     | KlimaDAO RA |
|-------------------------------------------------|-------------|---------|--------|----------------|
| Swap to pool token<br>(per swap)              | 0.3%          |              |        |             |
| Default Redeem from any pool                     |              | 0%         | 0%       |             |
| Selective Redeem from BCT                          |                   | 25%        |        |             |
| Selective Redeem from NCT                          |                  | 10%        |        |             |
| Selective Redeem from UBO                          |                  |              | 2.5% |             |
| Selective Redeem from NBO                          |                  |              | 2.5% |             |
| Retire your own project token                        |                  |              |        | 0%        |
| Redeem & retire pooled token<br>(% IN TONNES***) |  |        |        | 1%***          |

# Option Details
## Retire tco2/c3t you already own
* No fees.
* Why? The RA does not charge a fee if you are providing the project token to retire.

## Buy tco2/c3t from 🏷️ seller listing
* No fees.
* Why? USDC goes directly to carbonmark contract. No swaps or redeems needed.

## 'Retire Now' from 🏷️ seller listing
* No fees.
* Why? Under the hood this is just a combination of both steps above (buy asset -> retire it).
* NOTE: this feature is currently not available in Carbonmark but is under development starting with upgrades required in the retirement aggregator.

## 'Buy Now' from a 🤽 pool listing.
* No fees for the RA.
* Sushi fees apply depending on # of swaps.
* Pool fees apply unless you are redeeming the default project.
* Why? Under the hood, the RA is doing a swap via sushi to get to the target pool token, then using the pool token to redeem the desired project from the pool. The RA does not charge for redeeming, it only charges for redeeming and retire.

## 'Retire Now' from a 🤽 pool listing.
* 1% fee for the RA. The 1% aggregator fee is calculated as 1% of the tonnage being retired. For example, a default retirement of 1 tonne, paid for with BCT, adds a 0.01 BCT fee, for a total cost of 1.01 BCT. This value is converted to the payment token (for now, just USDC).
* Sushi fees apply depending on # of swaps.
* Pool fees apply unless you are redeeming the default project.

