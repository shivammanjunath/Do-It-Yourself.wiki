
1. Create a VM instance in Google Cloud (or AWS)
2. SSH to vm instance
3. First time setup, run commands mentioned below
      sudo apt-get update
      sudo apt-get install git-core
4. Create a new user (ex: gituser)
      sudo su -c 'adduser gituser'
5. Switch to new user account (gituser)
      sudo su - gituser
6. Create .ssh directory, grant permissions & create an empty file named ‘authorized_keys’
      mkdir .ssh
      chmod 700 .ssh
      touch .ssh/authorized_keys
      chmod 600 .ssh/authorized_keys

