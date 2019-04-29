# Technical Challenges
We came to solve a specific problem. It's ambitious and requires a lot of pieces to come together.

- Trusted decentralized identity
- Data privacy
- Getting valid data about users on chain (while preserving data privacy)
- Decentralized data storage
- Crowdfunded loans
- UX & blockchain


#### Trusted Decentralized Identity
After research, we realized that there are existing solutions here. One fit our use case almost perfectly, and solved the data validity problem as well.

Introduce...
##### Bloom (bloom.co)

#### Data Privacy
Bloom specified a format for storing data such that data could be verified on chain via merkle proof combined with the recorded signatures of subject & attester. However, the data is currently stored in a centralized fashion.

Alternatives we explored:
Stow Protocol - We're going with something simpler
3Box - Will incorporate as another identity attestation
Blockstack - Not ethereum based