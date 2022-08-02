## Account creation

Creates a BIP32/39 keypair according to [NIP-06](https://github.com/nostr-protocol/nips/blob/master/06.md)

```
import { createAccount } from '@arcadecity/use-arcade'

const { pubkey, privkey, mnemonic } = await createAccount()
```

## Use Arcade relay

```
import { useArcadeRelay } from '@arcadecity/use-arcade'

const [state, actions] = useArcadeRelay()
```