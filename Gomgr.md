In Tornado Outbreak, assets that are handled via Lua scripting rely on gomgr, or Game Object Manager. In addition, an Object ID, (OID) is also called upon via gomgr.

# Usage
`gomgr.getbyoid(16):addtoworld()`

For this example, we are telling the game to add the first tornado model into the game. Although the OIDs will vary depending on the level itself, the tornado's OID for Zephyr will always be 16.

# Playing animations
In addition of adding assets to load in-game, we can also utilize gomgr to tell an object to use a specific animation. For this particular example, we're telling the game to use the "avatar_opening" asset from Double Wide Damage. Then, telling it to use the assigned animation "cine_fly".

`
gomgr.getbyoid(488):dispatchlabel("cine_fly")
`