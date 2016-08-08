Welcome to the CrystalIrc wiki!

# Architecture

- **bot** extension specifics to the *client*. It is an easier interface to create IRC bots.
- **client** is the representation of an active and controllable client (bot, user, ...). It can send a message, receive and trigger hooks on them.
- **has_socket**
- **irc_sender**
- **server**

- **client/** includes the bindings and the connection protocols
- **commands/** API to create IRC messages
- **protocol/** API to represent IRC entities (chans, users, message, ...)
- **server/** contains server specifics
- **utils/** contains the hooking system, nick, and generic features
