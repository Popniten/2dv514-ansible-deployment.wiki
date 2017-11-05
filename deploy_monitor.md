## What it does:
Sets up a vm with node and pm2, pulls the [monitor](https://github.com/Fredriko83/monitor) from github runs npm install and starts the monitor with pm2.

## How to run:
The environment variables are encrypted in a vault si a password needs to be supplied when run.  
`ansible-playbook deploy_monitor.yml --ask-vault-pass`  
more information about the needed envs can be found in the [monitor](https://github.com/Fredriko83/monitor) repo
