This page is a running list of previous issues we have run into with their corresponding solutions.

### Closing an orphaned login

If for some reason your previous SSH was disrupted (e.g. internet connection issues) and a previous instance of your account is still logged in, follow the instructions from [this thread](https://superuser.com/questions/193168/how-can-i-logout-an-open-remote-ssh-session):

> Run `tty` on your current session, to find out on which tty you are working, so you do not log yourself out from current session. Run `w` to show you current users and associated pseudo-terminals (`tty`). Assuming that you are logged twice and there are no other users on your ssh server, your previous ssh session will be on `pts/0` and current on `pts/1`. To ditch the session on `pts/0` simply kill processes that are associated to it with:

```bash
pkill -9 -t pts/0 
```

### Closing an orphaned port

If for some reason a server is still open on some port, despite all accounts having logged off, follow the instructions from [this thread](https://stackoverflow.com/questions/24387451/how-can-i-kill-whatever-process-is-using-port-8080-so-that-i-can-vagrant-up/24388281):
