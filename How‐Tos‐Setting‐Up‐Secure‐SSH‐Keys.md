# Configure Secure SSH Keys

This setup allows you to use individual password protected SSH keys for individual repositories.

This guide will walk you through the process of creating password-protected SSH keys, adding them to your GitHub profile, creating a dedicated SSH config file for a specific key, and linking it to a local Git repository using a custom sshCommand. 


## Step 1: Generate a New SSH Key

1. Open a terminal.
2. Run the following command, replacing `your_email@example.com` with your Github email address & `your_filename` with an appropriate name. 
    
```sh 
ssh-keygen -t rsa -b 4096 -C "your_email@example.com" -f ~/.ssh/your_filename
```
3. At the prompt, "Enter passphrase (empty for no passphrase)," enter a secure passphrase for the key.

## Step 2: Add the SSH Key to Your GitHub Account

1. Copy the SSH key to your clipboard. (_If pbcopy isn't available, install xclip or just open the file and copy its contents manually._)

```sh 
 pbcopy < ~/.ssh/your_filename.pub
```



2. Go to GitHub and log in to your account.
3. Click your profile photo, then click Settings.
4. In the user settings sidebar, click SSH and GPG keys.
5. Click New SSH key or Add SSH key.
6. In the "Title" field, add a descriptive label for the new key.
7. Paste your key into the "Key" field.
Click Add SSH key.

Step 3: Create a Dedicated SSH Config File


1. Create a new SSH config file for your key. This example uses /Users/mc/.ssh/config-0xemc-carbonmark as mentioned.
    touch /Users/mc/.ssh/config-0xemc-carbonmark


2. Open the file in a text editor and add the following configuration, adjusting as necessary for your setup:
    Host github.com
      User git
      IdentityFile ~/.ssh/0xemc_rsa_carbonmark


This configuration tells SSH to use the 0xemc_rsa_carbonmark key for connections to github.com.
Step 4: Link the SSH Config to a Git Repository


1. Navigate to your local Git repository in the terminal.
2. Use the following command to set the custom SSH command for the repository. This tells Git to use the specified SSH config file for operations related to this repository.
    git config core.sshCommand "ssh -F ~/.ssh/config-0xemc-carbonmark"


Repeat Steps 3 and 4 for each repository or SSH key you wish to configure, creating separate config files as needed.

By following these steps, you can create password-protected SSH keys, add them to your GitHub profile, and configure your Git repositories to use specific SSH keys through dedicated SSH config files. This setup enhances the security and flexibility of your development workflow.