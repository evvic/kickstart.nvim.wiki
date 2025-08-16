# distant binary
## Install
[Install](https://distant.dev/getting-started/installation/unix/) distant binary first:
```bash
curl -L https://sh.distant.dev | sh
```
Update PATH in .zshrc:
```bash
echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.zshrc
source ~/.zshrc
```
## Start distant manager
Distant manager is a background process on your local machine for handling all the remote connections:
```bash
distant manager listen --daemon
distant manager list
+----------+----+--------+------+------+
| selected | id | scheme | host | port |
+----------+----+--------+------+------+
```
This needs to be running first before making a "distant connection"

> Note: use `ssh-add ~/.ssh/{your_remote_ssh_key}` to ensure sshd will see your key
## distant connect
With successfully connecting a remote server will return a session ID:
```bash
distant connect ssh://{MYREMOTEUSER}@111.111.111.111
2913755321
```
After connecting there are many dfferent commands that can be ran, read the distant reference. One example is jsut opening a shell:
```bash
distant shell
```
## distant launch
The difference between distant launch and distant connect is that `launch` installs the distant server on the remote machine. This has some benefits such as using the remote server's LSP and possibly better latency.
```bash
distant launch ssh://{MYREMOTEUSER}@111.111.111.111

Failed to connect to server

Caused by:
    Operation timed out (os error 60)
```
But I could not get `distant launch` to work, however, as long as distant connect works it's a similar experience I think.
# distant.nvim
## Plug-in setup
With the daemon running and at least `distant connect` working, the neovim plug-in should work. I use Lazy package manager and just copied what the [distant.nvim README](https://github.com/chipsenkbeil/distant.nvim) shows:
```lua
{
    'chipsenkbeil/distant.nvim', 
    branch = 'v0.3',
    config = function()
        require('distant'):setup()
    end
}
```
## DistantConnect
`:DistantConnect` uses the same syntax for a connection like the distant binary
```bash
:DistantConnect ssh://{MYREMOTEUSER}@111.111.111.111
```
With the connection established, now files and directories can be opened.
## DistantOpen
First run `:DistantOpen` on a directory or file. 
```bash
:DistantOpen
```
**BE WARNED!** This plug-in is definitely still not fully complete because features such as file creation on the remote host do not work.

Open a file on the remote machine and `:w` is overloaded to write the changes to the file on the remote machine.




