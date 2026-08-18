# VS Code Remote SSH
The Z Toolkit (ZTK) connects to your device using VS Code's [remote access over SSH](https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.remote-ssh) feature. This feature may behave differently compared to a typical SSH session.

## My remote session has an outdated environment or is seeing old system configuration.

When you first connect to the remote device, VS Code starts a server process running on the device to handle the connection. Shells and connections you make with ZTK will connect to the existing process if it's already running. This means that you may not see the latest updated environment or system configuration even after creating a new shell, or disconnecting and reconnecting. For example, a new group your user was added to may be missing from your login session.

**How to fix**: While connected to your device, open the VS Code command palette with `F1` or `Ctrl+Shift+P`, then search for and select "Remote-SSH: Kill current VS Code Server". This will kill the server process and disconnect you from your device. Then, reconnect using ZTK. VS Code will create a new server process with up-to-date information.

## More information

VS Code has documentation on their remote development over SSH features at https://code.visualstudio.com/docs/remote/ssh
