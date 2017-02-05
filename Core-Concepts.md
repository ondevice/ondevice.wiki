ondevice.io aims to give you access to all of your (SSH enabled) devices (even when they're behind a NAT or dynamic IP).  
We provide servers to tunnel your data 

## Design concepts

- Firewall friendliness
  - ondevice.io tunnels all the traffic through websocket connections over HTTPS. To routers and firewalls it looks like (and as a matter of fact is) regular HTTPS traffic.
- Scriptability
  - the `ondevice` commandline client is a thin wrapper around commands like `ssh` and `rsync`
  - device [properties](Properties) can be used to group and filter your devices as well as to keep track of maintenance scripts
- Scalability
  - Everything's designed for large scale usage:
  - Devices get random IDs by default (you can rename them though)
  - fully supports clone images (disk clones will get a new `devId` and will become 'children' of the original for easier management)
  - you can specify [properties](Properties) to keep track of certain characteristics of each device (OS, architecture, etc.)
- Usability:
  - whereever possible, the `ondevice` client tries to simply be a thin wrapper around the commands you already know (e.g. `ondevice ssh`, `ondevice rsync`)
- Privacy
  - We actually don't care what you tunnel through our network (the servers are protocol agnostic) and explicitly support the implementation of custom clients (our own are open source and there's public [API documentation][apidoc]
  - We don't have any way to execute code on your devices (unless you explicitly enable that on each device)



[apidoc]: https://api.ondevice.io/docs/v1.1.html