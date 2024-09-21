In Tornado Outbreak, assets that are handled via Lua scripting rely on gomgr, or Game Object Manager. In addition, an Object ID, (OID) is also called upon via gomgr.

# Usage
`gomgr.getbyoid(16):addtoworld()`

For this example, we are telling the game to add the first tornado model into the game. Although the OIDs will vary depending on the level itself, the tornado's OID for Zephyr will always be 16.