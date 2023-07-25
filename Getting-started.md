First you need to pull the dependecy. Use the file id from the the file with the `-dev` suffix.
I also recommend to download the sources jar provided by cf.
```gradle
api 'curse.maven:modularui-624243:4635659'
```

# Creating a GUI
This mod might overwhelm you and you don't know where to start. This page aims to help you figure that out.

First you need to think about what you want. Does your GUI need to be client side only or does it need to be on server side too?

Client side GUI's are much simpler than "synced" GUI's. So if you don't need to sync any data between client and server you probably want a client only GUI. Visit [Creating a client side UI](https://github.com/CleanroomMC/ModularUI/wiki/Creating-a-client-side-UI) to get started with that.

## How do I know if i need a synced GUI?
Anything that the user can see on the screen is client side. So if you want to display data in your GUI like a energy bar or an item in a slot, the data needs to exist on client side. But usually that data is only handled on the server side. A synced GUI does the work for you and sync the neccessary data to client side.