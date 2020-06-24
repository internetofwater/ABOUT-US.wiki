To Login to Remote Server:
`ssh username@hostname -i path/to/private/key`

Example for our remote server:
`ssh rapiduser@rapid-1304.vm.duke.edu -i /c/Users/wyseg/about_us_pkey`

Transferring files FROM your computer TO the remote computer:
`scp /path/to/local/file username@hostname:/path/on/remote/machine`

Transferring files TO your computer FROM the remote computer (just reverse the order):
`scp username@hostname:/path/on/remote/machine /path/to/local/file`

To transfer folders (and their contents) use the -r flag:
`scp -r /path/to/folder username@hostname:/path/on/remote/machine`

Useful commands to tell you what the heck is going on when you don't have a screen or mouse:
`htop` will open up a screen of running processes - it helps you understand if a particular process is consuming a lot of memory or resources.
`ps aux` will print out all the running processes on a computer - use `ps aux | grep python` to search for running python processes, for example
`netstat -anlp` will print out all the open sockets on the computer - use `netstat -anlp | grep 5000` to see if anything is listening on the 5000 port (to test if flask is running, for example)





