### Client
    System where in you download the files from Git Server Repository and work
    Generate a ssh key (procedure or steps are outside the scope of this document)

    After server setup clone the repository to your local system. It will be empty for the first time
        git clone gituser@<id-address / name>:/opt/<repo-name>.git
    At the end of successful cloning you should see message like :
        Cloning into '<repo-name>'...
        warning: You appear to have cloned an empty repository.

    How to push contents / files to git server is outside the scope of this document
    
### Server
1. Create a VM instance in Google Cloud (or AWS)
2. SSH to vm instance
3. First time setup, run commands mentioned below
      * sudo apt-get update
      * sudo apt-get install git-core
4. Create a new user (ex: gituser)
      * sudo su -c 'adduser **gituser**'
5. Switch to new user account (gituser)
      * sudo su - gituser
6. Create .ssh directory, grant permissions & create an empty file named ‘authorized_keys’
      * mkdir .ssh
      * chmod 700 .ssh
      * touch .ssh/authorized_keys
      * chmod 600 .ssh/authorized_keys
      * Switch back to previous user account (type 'exit') having sudo access
7. Restrict access to server and grant access permission only to Git Repository
      * sudo su -c \ "echo `which git-shell` >> /etc/shells"
      * sudo su -c 'usermod -s git-shell gituser'
      * sudo chsh gituser -s $(which git-shell)
8. Create a bare repository as root (ex: under /opt); replace <repo-name> with actual name you chose:
      * sudo git init --bare /opt/<repo-name>.git 
      * sudo chown -R gituser:gituser /opt/<repo-name>.git
      * sudo chmod -R 770 /opt/<repo-name>.git
9. Add public key generated in the client system
      * Copy the contents of 'id_rsa.pub' file in a client system
      * Append it to <b>/home/gituser/.ssh/authorized_keys</b> files in the server
      

