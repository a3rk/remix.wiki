# HT1: View-only wallet proof of reserves

**Regenerating a wallet using its address and private view key:**

With private view key and exported key images of any given wallet A belonging to entity X, entity Y may create wallet B independently by issuing the following command, `./build/release/bin/remix-wallet-cli --generate-from-view-key recreated-wallet-A.bin` and providing wallet A's address and private view key when prompted. 

**Determining a wallet's proof of reserves:**

By proof of reserves, or reserve proof, this means both the wallet's incoming and outgoing transaction, where allowing view only access to both simultaneously is not something a regenerated wallet alone would allow, leaving entity Y and their independently generated wallet B as a clone of wallet A to question whether or not wallet A has since spent the amounts verified to be (or in this hypothetical, to have been) in wallet A itself. 

In order to acquire legitimate proof of reserves for a view only wallet, follow the steps below:

1. Entity X opens wallet A using remix-wallet-cli, `./build/release/bin/remix-wallet-cli --wallet-file=wallet-A.bin`
2. Entity X generates the key images for wallet A, `[wallet REMXio]: export_key_images wallet-A-exported-key-images.bin`
2. Entity X provides wallet A's address, private view key, and file containing the exported key images, to Entity Y
3. Entity Y generates wallet B using wallet A's private view key, `./build/release/bin/remix-wallet-cli --generate-from-view-key wallet-B.bin`
4. Entity Y provides wallet A's address and private view key to remix-wallet-cli as they are prompted to do so during this wallet creation process
5. Entity Y imports wallet A's key images into wallet B, `[wallet REMXio]: import_key_images wallet-A-exported-key-images.bin`
6. Entity Y may now refresh their wallet B for the correct amount, or prove the account's reserves, specifically because Entity Y may now see all incoming and outgoing transfers for wallet A
7. Entity X may rest easy, knowing Entity Y may be able to proof the reserves of wallet A, but without wallet A's private spend key, wallet B is unable to sign transactions for this account and thus cannot transfer funds out of the account itself


