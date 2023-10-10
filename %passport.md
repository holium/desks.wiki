# Passport

Passport is a system of chained-signatures which allows a set of wallet addresses to attest to certain properties. Basically the passport is a typical user profile with things like `display-name` `avatar` `bio` etc, except it's all tied to ethereum addresses, and signed by those addresses to prove that this info came from this wallet. This system form the basis for a decentralized, verifiable, cryptographic identity. Within urbit, this system is implemented as an agent `%passport`, which uses `%bedrock` to store the chain links and current passport state, and serves them up on request (if the passport is marked as `discoverable`)

The `%passport` agent also handles contacts and friends.

Friends are just a representation of the relationship between two ships, `?(%pending-outgoing %pending-incoming %friend %rejected)`.

Contacts are a miniature, unverified snapshot of some of a ship's passport information, for the sake of quick ui rendering and richer ship-search.
```hoon
+$  contact
  $:  =ship
      avatar=(unit avatar)
      color=(unit @t) :: i.e. #FCFCFC
      bio=(unit @t)
      display-name=(unit @t)
  ==
```