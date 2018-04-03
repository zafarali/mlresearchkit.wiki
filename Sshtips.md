# Remote IPython Notebook 

1. Ssh into your lab machine (`ssh remote_user@remote_host`)
2. Open a tmux instance
3. Run ipython notebook: `ipython notebook --no-browser --port=8889`
4. Start a port forwarding instance: `ssh -N -f -L localhost:8888:localhost:8889 remote_user@remote_host`


# Remote Tensorboard

https://stackoverflow.com/questions/37987839/how-can-i-run-tensorboard-on-a-remote-server

# VPN via your university

```
ssh -ND 1080 username@labmachine
google-chrome --proxy-server="socks5://localhost:1080"
```