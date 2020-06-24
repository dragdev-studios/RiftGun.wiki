This page outlines all details for the two-way version of this module.

# Channelinfo

#### Aliases: ci, chaninfo, cinfo

##### Arguments: channel name (accepts partial)/ID

Displays information on a selected channel.

Shows you information on a channel before you open a rift in it

This should be used to make sure you got the right channel before opening.

---

# Channels

##### Arguments: Guild name (partial)/ID

Lists every channel in a server.

Key:

* `, `: Category
* `#`: Text Channel
* `🔈`: Voice Channel

![Example output of channels command](https://i.imgur.com/F7Knxcs.png)

---

# Close


#### Aliases: closerift, cf

##### Arguments: Notify (yes/no), Target Channel (name/ID)

Closes a rift. Pretty simple.

---

# Open

#### Aliases: Openrift, of

##### Arguments: Notify (yes/no), Target Channel (name/ID)

Opens a rift. Pretty simple.

---

# Rifts

#### Aliases: openrifts

Shows all valid, open rifts.

---

# Event listeners

## On-Message:

If the source message is in either a source or target channel, it will be relayed to the other side of the rift.

The bot that opened the rift's messages will not be send to avoid duplicate messages.