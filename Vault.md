Vault support is a thing and should work as normal. 

Vault has some limitations whereby the following has resolved it

# Vault is synced

While currency transactions isn't the most consuming activity, it's better to save as much as you can, therefore AccountInterface is asynced. This can conflicted with the old vault code, therefore vault will pause the synced thread until there is a result. This gives the effects of synced without actually being synced code

# Vault can only support one currency

By default the vault emulation will take the default currency, however this can be changed in the config 