Welcome to the omni_converter wiki!

Spins up a simple httpd. By Default on Port 8000. Can be overwritten by passing the port number as an argument.

Script catches everything after the first '/' as the DL-Target and passes this to a child-process where it loads the video and stores this as an mp3-file

http://domain.com:[Port]/[DL-Target]::[arg1]::[argX]

after the URL you can pass arguments, separated by '::' to change the behaviour of the DL:
* list = download a playlist behind [DL-Target]
* debug = be verbose, spit out infos in the backend (tty) and frontend (html)
* nodl = do not launch a chil-process and skipp the DL

\
... more to come