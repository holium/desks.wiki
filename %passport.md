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

There is a lot of metadata associated with the passport system, but at it's core, it's a series of fairly simple "links" which describe some change to the passport state that is being made, which means that the current passport state is just the result of applying all the links in order. The specified links are:
```hoon
+$  passport-link
  $%  [%edge-add from-link-hash=@t to-link-hash=@t key=@t value=@t]
      [%edge-remove link-hash=@t]
      [%entity-add address=@t address-type=@t name=@t]
      [%entity-remove name=@t]
      [%key-add address=@t address-type=@t name=@t]
      [%key-remove address=@t]
      [%post-add type=@t data=json]
      [%post-edit link-hash=@t type=@t data=json]
      [%post-remove link-hash=@t]
      [%name-record-set name=@t record=@t]
      [%token-burn from-entity=@t amount=@rd]
      [%token-mint to-entity=@t amount=@rd]
      [%token-transfer to-entity=@t amount=@rd]
  ==
```

but currently the only necessary ones are `%name-record-set` `%key-add` `%key-remove` and the initial `PASSPORT_ROOT` link.

## example

an sample passport record coming back from the `/our-passport.json` scry
```json
{
    "nfts": [],
    "cover": null,
    "discoverable": true,
    "contact": {
        "avatar": {
            "img": "https://steamavatar.io/img/1477787732RP7QJ.jpg",
            "type": "nft"
        },
        "bio": "Just another test moon",
        "ship": "~ribfer-dozset-tolwer-mogmer",
        "display-name": "Polygon duck",
        "color": "#B17BD7"
    },
    "user-status": "online",
    "recommendations": [],
    "crypto": {
        "pki-state": {
            "entity-to-value": {
                "passport_root": 1728
            },
            "address-to-entity": {
                "0xB983B84AD18A92448727647Ff98EC95Fd2201C9A": "passport_root",
                "0x9b3D8208357155c9962EcE54C124C26ca907c3fE": "passport_root",
                "0x2869176b453C675fB78f120AcF2BFa6FA816b0A5": "passport_root"
            },
            "address-to-nonce": {
                "0xB983B84AD18A92448727647Ff98EC95Fd2201C9A": 0,
                "0x9b3D8208357155c9962EcE54C124C26ca907c3fE": 2,
                "0x2869176b453C675fB78f120AcF2BFa6FA816b0A5": 0
            },
            "chain-owner-entities": [
                "passport_root"
            ],
            "entity-to-addresses": {
                "passport_root": [
                    "0x9b3D8208357155c9962EcE54C124C26ca907c3fE",
                    "0x2869176b453C675fB78f120AcF2BFa6FA816b0A5",
                    "0xB983B84AD18A92448727647Ff98EC95Fd2201C9A"
                ]
            }
        },
        "previous-epoch-hash": "0x00000000000000000000000000000000",
        "sig-chain-settings": {
            "epoch-length": 12,
            "data-state": {
                "NAME_RECORD": {}
            },
            "signing-key": "0x9b3D8208357155c9962EcE54C124C26ca907c3fE",
            "new-entity-balance": 144
        },
        "timestamp": 1696956121813,
        "data-block-number": 0,
        "data-structs": {
            "struct-names": [
                "NAME_RECORD"
            ],
            "struct-types": ""
        },
        "transaction-types": {
            "link-structs": "",
            "link-names": [
                "ENTITY_ADD",
                "ENTITY_REMOVE",
                "KEY_ADD",
                "SIGNED_KEY_ADD",
                "KEY_REMOVE",
                "NAME_RECORD_SET"
            ]
        },
        "epoch-block-number": 0,
        "link-id": "PASSPORT_ROOT"
    },
    "addresses": [
        {
            "crypto-signature": {
                "signature-of-hash": "0x43de123e0d869f266a49e15fb8ea26d4bc52d8d50328cbb77fb870f8f4686069234bfc35a5cf57b81411f28ff89dcf13d9503d273baa14d9842baf121b6897e51c",
                "data": "{\"link-id\":\"PASSPORT_ROOT\",\"epoch-block-number\":0,\"data-block-number\":0,\"timestamp\":1696956121813,\"previous-epoch-hash\":\"0x00000000000000000000000000000000\",\"pki-state\":{\"chain-owner-entities\":[\"passport_root\"],\"entity-to-addresses\":{\"passport_root\":[\"0x9b3D8208357155c9962EcE54C124C26ca907c3fE\"]},\"address-to-nonce\":{\"0x9b3D8208357155c9962EcE54C124C26ca907c3fE\":0},\"entity-to-value\":{\"passport_root\":1728},\"address-to-entity\":{\"0x9b3D8208357155c9962EcE54C124C26ca907c3fE\":\"passport_root\"}},\"transaction-types\":{\"link-names\":[\"ENTITY_ADD\",\"ENTITY_REMOVE\",\"KEY_ADD\",\"SIGNED_KEY_ADD\",\"KEY_REMOVE\",\"NAME_RECORD_SET\"],\"link-structs\":\"\"},\"data-structs\":{\"struct-names\":[\"NAME_RECORD\"],\"struct-types\":\"\"},\"sig-chain-settings\":{\"new-entity-balance\":144,\"epoch-length\":12,\"signing-key\":\"0x9b3D8208357155c9962EcE54C124C26ca907c3fE\",\"data-state\":{\"NAME_RECORD\":{}}}}",
                "hash": "0x5f620570e881079da666cc52904e0be7cfcb4a422dd51a4623a38e65b4b09355",
                "pubkey": "0x04895002135c9fd32d766daa76bf0e53e7b1c310cd35ca7443e986ee3a87a152cfefd1202406534faf4ed71990de8b955c8d130b96109e9bf7f92882f5dfdad5c4"
            },
            "address": "0x9b3D8208357155c9962EcE54C124C26ca907c3fE",
            "wallet": "metamask",
            "pubkey": "0x04895002135c9fd32d766daa76bf0e53e7b1c310cd35ca7443e986ee3a87a152cfefd1202406534faf4ed71990de8b955c8d130b96109e9bf7f92882f5dfdad5c4"
        },
        {
            "crypto-signature": {
                "signature-of-hash": "0xba7f289e39a6cd6ab23bccae63978334316098d3419577fbfc8bf563a3c7d71b2ad60d83156657eae1ef74ab82f3b2caa6c3b8e70a05e45fa6469dacc0ffc7021b",
                "data": "{\"link-metadata\":{\"from-entity\":\"passport_root\",\"signing-address\":\"0x9b3D8208357155c9962EcE54C124C26ca907c3fE\",\"value\":1,\"link-id\":\"KEY_ADD\",\"epoch-block-number\":0,\"previous-epoch-nonce\":0,\"previous-epoch-hash\":\"0x00000000000000000000000000000000\",\"nonce\":0,\"previous-link-hash\":\"0x00000000000000000000000000000000\",\"data-block-number\":0,\"timestamp\":1696956121818},\"link-data\":{\"address\":\"0x2869176b453C675fB78f120AcF2BFa6FA816b0A5\",\"address-type\":\"metamask\",\"entity-name\":\"passport_root\"}}",
                "hash": "0x9fdfe548ffd5d3512860491d0658f1e3bd8fea25594f7a329fb429f1ebdca3d2",
                "pubkey": "0x04895002135c9fd32d766daa76bf0e53e7b1c310cd35ca7443e986ee3a87a152cfefd1202406534faf4ed71990de8b955c8d130b96109e9bf7f92882f5dfdad5c4"
            },
            "address": "0x2869176b453C675fB78f120AcF2BFa6FA816b0A5",
            "wallet": "metamask",
            "pubkey": ""
        },
        {
            "crypto-signature": {
                "signature-of-hash": "0x999fcb1da0e56f1ac0d6a26db510697231d68ebcabe9b85f1846c4c859c0b97505fa240a0c37d0627780dd4df9591900df6b68038c351e281d5e64849901b5f11b",
                "data": "{\"link-metadata\":{\"from-entity\":\"passport_root\",\"signing-address\":\"0x9b3D8208357155c9962EcE54C124C26ca907c3fE\",\"value\":1,\"link-id\":\"SIGNED_KEY_ADD\",\"epoch-block-number\":0,\"previous-epoch-nonce\":0,\"previous-epoch-hash\":\"0x00000000000000000000000000000000\",\"data-block-number\":1,\"nonce\":1,\"previous-link-hash\":\"0x9fdfe548ffd5d3512860491d0658f1e3bd8fea25594f7a329fb429f1ebdca3d2\",\"timestamp\":1696956121821},\"link-data\":{\"address\":\"0xB983B84AD18A92448727647Ff98EC95Fd2201C9A\",\"address-type\":\"metamask\",\"entity-name\":\"passport_root\",\"address-signature\":\"0x1fcfa16264d640480517e164c7254a584f84cebcac572627578b9e868b56800e2b8fa2124765ace4c1284a6c6020f4d0451887892488a069a83e09fe0a25abaa1c\"}}",
                "hash": "0xb343610b36b9a03ce6dc5bd4f6f3c584858841be8f8c2f2b7f2563f4d1885cc8",
                "pubkey": "0x04895002135c9fd32d766daa76bf0e53e7b1c310cd35ca7443e986ee3a87a152cfefd1202406534faf4ed71990de8b955c8d130b96109e9bf7f92882f5dfdad5c4"
            },
            "address": "0xB983B84AD18A92448727647Ff98EC95Fd2201C9A",
            "wallet": "metamask",
            "pubkey": "0x04fbda43a08ce19ee7b405efede4db2ec6f835417843a3faba90d0976239fe1768de1a3c860967f5292a249f9f37b298c776435d1954e3385c04e751ff2e2ef4b1"
        }
    ],
    "default-address": "0x9b3D8208357155c9962EcE54C124C26ca907c3fE",
    "chain": [
        {
            "signature-of-hash": "0x43de123e0d869f266a49e15fb8ea26d4bc52d8d50328cbb77fb870f8f4686069234bfc35a5cf57b81411f28ff89dcf13d9503d273baa14d9842baf121b6897e51c",
            "link-type": "PASSPORT_ROOT",
            "data": "{\"link-id\":\"PASSPORT_ROOT\",\"epoch-block-number\":0,\"data-block-number\":0,\"timestamp\":1696956121813,\"previous-epoch-hash\":\"0x00000000000000000000000000000000\",\"pki-state\":{\"chain-owner-entities\":[\"passport_root\"],\"entity-to-addresses\":{\"passport_root\":[\"0x9b3D8208357155c9962EcE54C124C26ca907c3fE\"]},\"address-to-nonce\":{\"0x9b3D8208357155c9962EcE54C124C26ca907c3fE\":0},\"entity-to-value\":{\"passport_root\":1728},\"address-to-entity\":{\"0x9b3D8208357155c9962EcE54C124C26ca907c3fE\":\"passport_root\"}},\"transaction-types\":{\"link-names\":[\"ENTITY_ADD\",\"ENTITY_REMOVE\",\"KEY_ADD\",\"SIGNED_KEY_ADD\",\"KEY_REMOVE\",\"NAME_RECORD_SET\"],\"link-structs\":\"\"},\"data-structs\":{\"struct-names\":[\"NAME_RECORD\"],\"struct-types\":\"\"},\"sig-chain-settings\":{\"new-entity-balance\":144,\"epoch-length\":12,\"signing-key\":\"0x9b3D8208357155c9962EcE54C124C26ca907c3fE\",\"data-state\":{\"NAME_RECORD\":{}}}}",
            "hash": "0x5f620570e881079da666cc52904e0be7cfcb4a422dd51a4623a38e65b4b09355"
        },
        {
            "signature-of-hash": "0xba7f289e39a6cd6ab23bccae63978334316098d3419577fbfc8bf563a3c7d71b2ad60d83156657eae1ef74ab82f3b2caa6c3b8e70a05e45fa6469dacc0ffc7021b",
            "link-type": "KEY_ADD",
            "data": "{\"link-metadata\":{\"from-entity\":\"passport_root\",\"signing-address\":\"0x9b3D8208357155c9962EcE54C124C26ca907c3fE\",\"value\":1,\"link-id\":\"KEY_ADD\",\"epoch-block-number\":0,\"previous-epoch-nonce\":0,\"previous-epoch-hash\":\"0x00000000000000000000000000000000\",\"nonce\":0,\"previous-link-hash\":\"0x00000000000000000000000000000000\",\"data-block-number\":0,\"timestamp\":1696956121818},\"link-data\":{\"address\":\"0x2869176b453C675fB78f120AcF2BFa6FA816b0A5\",\"address-type\":\"metamask\",\"entity-name\":\"passport_root\"}}",
            "hash": "0x9fdfe548ffd5d3512860491d0658f1e3bd8fea25594f7a329fb429f1ebdca3d2"
        },
        {
            "signature-of-hash": "0x999fcb1da0e56f1ac0d6a26db510697231d68ebcabe9b85f1846c4c859c0b97505fa240a0c37d0627780dd4df9591900df6b68038c351e281d5e64849901b5f11b",
            "link-type": "SIGNED_KEY_ADD",
            "data": "{\"link-metadata\":{\"from-entity\":\"passport_root\",\"signing-address\":\"0x9b3D8208357155c9962EcE54C124C26ca907c3fE\",\"value\":1,\"link-id\":\"SIGNED_KEY_ADD\",\"epoch-block-number\":0,\"previous-epoch-nonce\":0,\"previous-epoch-hash\":\"0x00000000000000000000000000000000\",\"data-block-number\":1,\"nonce\":1,\"previous-link-hash\":\"0x9fdfe548ffd5d3512860491d0658f1e3bd8fea25594f7a329fb429f1ebdca3d2\",\"timestamp\":1696956121821},\"link-data\":{\"address\":\"0xB983B84AD18A92448727647Ff98EC95Fd2201C9A\",\"address-type\":\"metamask\",\"entity-name\":\"passport_root\",\"address-signature\":\"0x1fcfa16264d640480517e164c7254a584f84cebcac572627578b9e868b56800e2b8fa2124765ace4c1284a6c6020f4d0451887892488a069a83e09fe0a25abaa1c\"}}",
            "hash": "0xb343610b36b9a03ce6dc5bd4f6f3c584858841be8f8c2f2b7f2563f4d1885cc8"
        }
    ]
}
```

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