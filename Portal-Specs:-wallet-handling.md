# Wallet/keystore handling

# "First visit"

This is the default modality on a first visit on a new device 

* User arrives on app with no keystore in localStorage (no items of the form `localStorage.getItem('keystore-*')`  are found in localStorage)
* A new address is generated for the user (on the basis of a new mnemonic)
* The wallet is now unloccked and ready for sigining transactions (accessible as `paratii.eth.wallet`)
* The serialized wallet encrypted using a default passowrd (`password`) and saved in localStorage (using the key `keystore-anon`)
* The mnemonic is saved in localStorage (`mnemonic-anon`) as well (so we can show it to the user if he/she wants to see it)

# "Anonymous Usage"

If the user takes no specific action, she will continue to use the wallet encrypted by `password`. 
* User arrives on app and finds a keystore under `localStorage.getItem('keystore-anon')`
* App tries to unlock the account with default password `password`
* If the app succeeds, user continues as on first visit
* (If the password was different, the user must have set a different password, and we go the the case below)

# "Securing and personalizing the account"

The default anonymous usage is not very secure, with mnemonic saved unencrypted, and wallet encrypted by "password". 

The user can be prompted to do the following actions, at opportune moments (that are still to be decided)

* Choose a password. After that, localStorage will be updated: `keystore-anon` will be deleted, 
the wallet will be encrypted with the `newPassword`, and so will be the mnemoni, and saved under `keystore-{address}` and `mnemonic-{address}`

The user can at any time create a new profile. She must choose a password first, though, to secure her account.
The profile information is saved on the blockchain.

The user can at any time see her mnemonic. She should also be prompted to save the mnemonic when she changes the password.



# "Existing user on known device" 

If an encrypted keystore is found on the device, the device must be of an identified user.

* User logs in, app find an encrypted keystore in `localStorage.getItem('keystore-{address}')`
* App asks user for the password (we may save a cookie with the password to make this more transparent)
* Keysore is unlocked and can transact now


# "Existing user on new device"

The user has created an account on device A, now visits paratii on device B. 

* User logs in on device B. An anonymous account will be created by default
* User wants to use her existing account. She will (**where?**) be prompted to insert the mnemonic from device A.
* She can now choose a password (which is local for device B, and can be different from that of device A)
* Serialized wallet and mnemonic are saved as before

# "Log out"

There is no real "log out" action, but we may add the possibility to lock the wallet. "Locking the wallet" means: removing the decrypted wallet from the state - we'd only have the serialized encrypted wallet in localstorage. Note that the application is basically unusable without having a wallet.  The user can unlock the wallet by inserting the (local storage) password, or, alternatively, regenerate it  with the 12-word seed.

# "Multiple users on the same device"

If more than a single user want to use the same device, we must have a mechanism to save different wallets in localstore and access them.

**this case considerably complicates matters, both UX as well as storage - I'd leave it in the backlog for now**

* User arrives on new device which already as a non-anonymous keystore
* User is prompted for the password but *also get the choice to create a new account*; user chooses the latter
* A new account is created (just as when in anonymous navigation)










