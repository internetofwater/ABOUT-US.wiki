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


***

Updating Code on the server side webpage:

1. To start up the server:
$ ssh rapiduser@rapid-1304.vm.duke.edu -i Documents/Data+/about_us_pkey

2. To activate the environment:
$ source activate water_env

3. To navigate to the right folder
$ cd ABOUT-US/website

4. $ screen -ls to see all the current screens, $ screen -r [put screen id here] to enter a specific screen

5. Getting the newest code:
$ git pull

6. To set the page as the flask app:
$ export FLASK_APP=utilitypage.py

7. to set the specific port where the webpage will exist:
$ export FLASK_RUN_PORT=3000 
   
8. to shift the usual part 80 which is for website deployment usually to port 3000 instead which is where our page is:
$ sudo iptables -t nat -A PREROUTING -i eth0 -p tcp --dport 80 -j REDIRECT --to-port 3000

9. to run the flask app on the correct ip:
$ flask run --host=67.159.92.20

10. once page is running on 67.159.92.20:3000:
Ctrl+a then press d to detach the screen and go back to the server

***
