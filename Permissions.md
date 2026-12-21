# Permissions

EasySplitScreen needs no permissions. It is a client mod and works only in your own singleplayer world, so there are no permission levels and no LuckPerms setup.

---

## Who can join

Only the second game that the mod starts itself can join, and only from your own computer:

- Your world is opened on the loopback address `127.0.0.1` only
- The second game presents a random one-time ticket in the handshake
- Every other network login is checked as usual
- Nobody can join under your name or under the name of a player who is already connected
- Your Minecraft access token is not passed to the second game

Split screen starts only when you are signed in with a valid Minecraft account.
