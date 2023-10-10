# Passport

Passport is a system of chained-signatures which allows a set of wallet addresses to attest to certain properties. Basically the passport is a typical user profile with things like `display-name` `avatar` `bio` etc, except it's all tied to ethereum addresses, and signed by those addresses to prove that this info came from this wallet. This system form the basis for a decentralized, verifiable, cryptographic identity. Within urbit, this system is implemented as an agent `%passport`, which uses `%bedrock` to store the chain links and current passport state, and serves them up on request (if the passport is marked as `discoverable`)

## details

The passport type is defined in bedrock as:
```hoon
+$  passport
  $:  =contact
      cover=(unit @t)
      user-status=?(%invisible %online)
      discoverable=?
      nfts=(list linked-nft)
      addresses=(list linked-address)
      default-address=@t
      recommendations=(set rich-ref)
      chain=passport-chain
      crypto=passport-crypto
  ==
```

But really, all that is needed to reconstruct the whole thing is the `chain=passport-chain` which is an ordered list of `passport-link-container`s
```hoon
+$  passport-chain  (list passport-link-container)
+$  passport-link-container   [link-type=@t data=@t hash=@t hash-signature=@t]
```
From this information, any system, urbit or javascript or whatever, that knows the passport specification, can reconstruct all the other fields. The reference implementation for this lives at https://github.com/holium/signature-chain-js

## misc

The `%passport` agent also handles contacts and friends.

Friends are just a representation of the relationship between two ships:
```hoon
+$  friend
  $:  =ship
      ::pending-outgoing = WE asked `ship` to be friend
      ::pending-incoming = `ship` asked US to be friend
      ::friend = pending `ship` accepted to be friend
      ::rejected = pending `ship` rejected to be friend
      status=?(%pending-outgoing %pending-incoming %friend %rejected)
      pinned=?
      mtd=(map @t @t)
  ==
```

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