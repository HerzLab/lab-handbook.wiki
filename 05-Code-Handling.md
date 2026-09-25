# Chapter 5: Code Handling

@[toc](Table of Contents )
The Lab uses Python to perform the vast majority of data analyses. We are continously working on developing data processing and analyses pipeline. However, some of the data analyses are still done using Rhino, a server owned by UPenn.

## 5.0 Connecting to JupyterLab through the lab's High Performance Computing (HPC)
To connect to JupyterLab through the lab’s High Performance Computing (HPC) system, follow these detailed steps. This process will allow you to launch a remote Jupyter environment that runs on the HPC while being accessed from your local machine via a browser — ideal for working with large datasets or leveraging the lab's compute power.

### 🧭 Step-by-Step Instructions:
 0. **Log into the HPC and do your initial setup**
- Log into the HPC (e.g., using SSH)

    `ssh <username>@hpc-compute-node10pa.jefferson.edu`

- If you have never used the oceanus before, please run this command:

    `/oceanus/collab/herz-lab/opt/setup_lab_member.sh`

    - This is needed only upon first usage. You can check if this has already been setup by typing the command `herzlab`
If you have not set it up yet it will say `"bash: herzlab: command not found"`
If you have set it up then it will put you into the  "/oceanus/collab/herz-lab" folder and not say anything

 1. **Navigate to Your Working Directory**

    You’ll want to switch to the directory where your work will reside.

    You usually have two main options:
    

     1. Your personal home directory `cd ~`
     2. The lab scratch directory `cd $HERZLAB/herz-lab`
     
    Note that the scratch directory is used for very temporary things. It will be emptied at different points (but we won't erase files that are less than 1 month old).

2. **Start a JupyterLab Session on the HPC**
 

    Run the command: `startjupyter`

    This is a wrapper script (or SLURM job) that launches a JupyterLab session on one of the compute nodes. Behind the scenes, it handles the resource allocation, queues a job (if needed), and starts a Jupyter server.

Once it runs successfully, you’ll see a long output like this:


    srun: job 1268741 queued and waiting for resources
    srun: job 1268741 has been allocated resources
    Starting Jupyter Lab
    ssh -L 8000:localhost:8000 nxh177@hpc-compute-node16pa.jefferson.edu
    [I 2025-07-24 13:13:27.961 ServerApp] jupyter_lsp | extension was successfully linked...
        
        To access the server, open this file in a browser:
            file:///oceanus/collab/InternalJeff/users/nxh177/.local/share/jupyter/runtime/jpserver-2234212-open.html
        Or copy and paste one of these URLs:
            http://localhost:8000/lab?token=16dd3cc8585f940f17e653b27a9550c5c2507b4248ed1cc4
            http://127.0.0.1:8000/lab?token=16dd3cc8585f940f17e653b27a9550c5c2507b4248ed1cc4 ...


3. **Create an SSH Tunnel From Your Local Machine**
Open a second terminal on your local computer (not on the HPC), and copy-paste the first SSH command shown in the output — it will look like:

    `ssh -L 8000:localhost:8000 nxh177@hpc-compute-node16pa.jefferson.edu`

    This sets up a secure tunnel between your local machine and the compute node running JupyterLab.

    Leave this terminal window open — it must stay active the entire time you’re using JupyterLab.


4. **Open JupyterLab in Your Browser**
Finally, go back to the terminal where your were running startjupyter, locate the full HTTP URL (starting with http://localhost:8888/?token=...), and copy it.

    paste it into your web browser’s address bar.

    This opens a remote instance of JupyterLab, running on the HPC but accessible as if it were local. 
    
You can now use Jupyter to run notebooks, analyze data, or prototype code while harnessing the power and memory of the HPC backend.

## 5.0.1 Troubleshooting
### 1. Check permissions and ownership

For example, under **task_laptop** folder:

    ls -l
 

Use the code above to check ownership. Below is the explanation of the output.

   

     drwxr-xr-x  4 sxq124 COLLAB  4096 Aug  6 12:03 session_4 3
    │─────────┬───────────────────────────────────────────────────────────────
    │         └─► 10-char mode:
    │             [0] file type: d=dir, -=regular file, l=symlink, c/b=char/block dev, s=socket, p=FIFO
    │             [1-3]  user  perms: r w x
    │             [4-6]  group perms: r w x
    │             [7-9]  other perms: r w x
    │             (a “-” means that permission is absent)
    │
    ├─ 4               = hard link count (dirs: 2 + number of subdirs)
    ├─ sxq124          = owner (user)
    ├─ COLLAB          = group
    ├─ 4096            = size in bytes (for dirs: metadata for entries)
    ├─ Aug 6 12:03     = last modification time
    └─ session_4 3     = name (note the space → quote it when using in commands)

**Directory permission meanings (handy!)**

r = list names in the directory

w = add/delete/rename entries in the directory

x = enter/traverse the directory
(So deleting needs write on the parent dir, and traversing needs execute.)

**How to edit ownership** 

    chmod -R u+wX -- 'session_4 3' task_laptop
Interpretation:

    chmod → change permissions (“mode”).
    
    -R → recursive: apply to the directory and everything inside.
    
    u+wX → for the owner (u):
    
    +w add write permission.
    
    +X add execute/search only on directories (and on files that are already executable).
    Why capital X? It avoids making every file executable—lowercase x would.
    
    -- → end of options; everything after is treated as a path (safety if a name starts with -).
    
    'session_4 3' task_laptop → the targets. The quotes handle the space in session_4 3.

**What it accomplishes**

Directories like dr-xr-xr-x become drwxr-xr-x so you can enter and delete their contents.

Regular files won’t suddenly become executable unless they already were; they’ll just gain owner-write if they didn’t have it.

**Quick before/after examples**

Dir: dr-xr-xr-x → drwxr-xr-x

File (non-exec): -r--r--r-- → -rw-r--r--

File (already exec): -r-xr-xr-x → -rwxr-xr-x

## 5.1. Computational Memory Lab Workshop - Setup

### 5.1.1. First Getting Access to Rhino

Access to the Kahana lab data is done by logging into Rhino, their computing cluster. In order to set up an account , the following steps need to be completed: If you have a Windows computer which does not already have ssh, install ssh. (This is already present for MacOS and Linux computers, so skip ahead to step 2 for these.)

A url describing the steps: https://learn.microsoft.com/en-us/windows-server/administration/openssh/openssh_install_firstuse?tabs=gui

1. Create an ssh key (if you have not already done so for another purpose). In a terminal/command-prompt run: ssh-keygen

    - Press enter at the first prompt to accept the default location. When prompted to create a password, choose a secure password. Note that you can update this password later with “ssh-keygen -p”.

    - Note that on some 2018 era or earlier Macs, it is necessary to run “ssh-keygen -t ecdsa” instead of just “ssh-keygen”, in which case the subsequent step will utilize ~/.ssh/id_ecdsa.pub

2. Find your ssh public key location.

    - Mac/Linux: cat ~/.ssh/id_rsa.pub

    - Windows: C:\Users<username>.ssh\id_rsa.pub (open w/ notepad or other text editor)

3. Copy and paste the full text from that id_rsa.pub into an email response to Ryan along with: First Name, Last Name, email address to use, usernamechoice

    - Please ask a lab member or Noa to get connected to Ryan and receive his email.

4. Install the Google Authenticator app on your phone. This will be required for the first connection to rhino to setup 2FA, otherwise the account will need to be reset.

5. Wait for your account activation email.

### 5.1.2. Accessing Rhino on Multiple Devices (after getting your personal folder)

Now that you have access to the account, you can manage your own ssh keys. If you ssh in Rhino, you can add your own additional ssh public keys to the file in ~/.ssh/authorized_keys with each public key on a separate line, for as many devices as you want to have access with. (One at work and one at home is very common, for example. Or a desktop and a laptop).

Other lab members or Noa should be able to help you with cd’ing into that directory and adding an ssh public key there with vim, if this process is unfamiliar to you.

However, using OS X (terminal commands like cd) and vim are very common things (not specific to Rhino) for which there is tons of documentation available online. Those will be worth learning if they’re unfamiliar, as there are lots of little issues and things you’ll hit with analyses that will go smoother if you can ssh in, navigate around, and edit text files. Good starting vim familiarity is available by ssh’ing in and running the command “vimtutor” and following the instructions there (takes about 30 minutes).

    ssh-keygen
    ssh-keygen -y 
You will first create a new public key on the new device and copy the public key to your rhino computer.

On your rhino computer, replace "YOU KEY HERE" with your public key:
   

    cd ~/.ssh
    chmod u+w authorized_keys
    echo "YOUR KEY HERE" >> authorized_keys
    chmod u-w authorized_keys

Now, you are able to login to rhino in another device.

### 5.1.3. Connecting to Rhino

In the terminal, type the following. Please note that instead of ‘noaherz,’ you should use your own username.

    ssh noaherz@rhino2.psych.upenn.edu

### 5.1.4. Connecting to Rhino for Jupyter use

In the terminal, type the following. Please note that instead of ‘noaherz,’ you should use your own username.

    ssh -L8000:rhino2.psych.upenn.edu:9500 noaherz@rhino2.psych.upenn.edu

Then, in your browser, navigate to https://127.0.0.1:8000/user/noaherz/lab

Once again, change ‘noaherz’ to your username.


(Try Safari if Chrome doesn’t work). This will allow you to connect to Jupyterlab and see the data stored on the Rhino account without being connected to the UPenn Wi-Fi.

### 5.1.5. Copying from Rhino to Your Local Computer

`scp changeUSERNAME@rhino2.psych.upenn.edu:changePATH/changeFILENAME .`

That period at the end is for “put it in the current directory.” You can also put a path after the : like `~/directory/file.gz`

### 5.1.6. Copying from Rhino to Jefferson's HPC cluster on Jefferson HPC

You will

 - make sure SSH key-based login from Jefferson HPC → Rhino works 
 - Use `scp` on Jefferson HPC to pull data from Rhino

**Step 1:** 

Get the Public Key from Jefferson HPC ***On Jefferson HPC*** (compute or    login node):    

    cat ~/.ssh/id_ed25519.pub

   If this command says "No such file or directory" then generate a new key and run the cat command again: 
   
    ssh-keygen -t ed25519
    cat ~/.ssh/id_ed25519.pub


Then, retrieve the public key with: 
    

    ssh-keygen -y
        
**Step 2:** 

Add Jefferson's Public Key to Rhino
***On Rhino***, log in as your Rhino <user>:

    ssh <user>@rhino2.psych.upenn.edu

Then add <YOUR_KEY> to the authorized_keys file
Make sure to replace <YOUR_KEY> with the full actual public key from Step 1

    cd ~/.ssh
    chmod u+w authorized_keys
    echo <YOUR_KEY> >> authorized_keys
    chmod u-w authorized_keys

**Step 4:** 

Test SSH Access from Jefferson → Rhino

***On Jefferson HPC (from any node but node01, on which external ssh does not run for an unknown reason) ***, run:

    ssh <user>@rhino2.psych.upenn.edu

You should connect without being prompted for a password. If so  you’re ready. You can run "exit" to leave Rhino.

    exit

**Step 5:** 

Copy Folder from Rhino Using scp ***on Jefferson HPC***
(any node with internet access and not node01):

    scp -r <user>@rhino2.psych.upenn.edu:<PATH_ON_RHINO> <PATH_ON_OCEANUS>

 ***Example:***
 

    scp -r shiqiqiu@rhino2.psych.upenn.edu:/home1/shiqiqiu/folder /oceanus/collab/herz-lab/shiqiqiu/

<br>**Tip:** 
Copy a Single File to Test First

    scp shiqiqiu@rhino2.psych.upenn.edu:/home1/shiqiqiu/test.txt ~/.

**Tip:** Folder vs File

For a folder, you need the "-r" flag at the beginning. For a file, you do not

    scp shiqiqiu@rhino2.psych.upenn.edu:/home1/shiqiqiu/file.txt ~/.
    
    scp -r shiqiqiu@rhino2.psych.upenn.edu:/home1/shiqiqiu/folder ~/.


### 5.1.7. Saving figures for presentation
When creating figures in Python, it's preferable to save them in a format that enables easy editing later on. 

Use this syntax to save your figure as a pdf:

`plt.savefig(f"{write_fig_path}/figname.pdf",transparent=True,bbox_inches='tight', pad_inches=0.08, format='pdf')`

## 5.2. Computational Memory Lab Workshop - Assignments

### 5.2.1. Setting Up the CML Workshop

Information pertaining to the workshop, including further instructions on how to start as well as the GitHub link, are at the following website: 

 https://github.com/pennmem/COGS4290_DataMemoryBrains
 
(old version: https://github.com/pennmem/CMLWorkshop).
 
To download the necessary packages and files, type the following in terminal:

git clone <insert GitHub link from the website above>

### 5.2.2. Completing the CML Workshop

Noa may assign you to complete the workshop to acquire a basic understanding and framework of the coding skills necessary for things such as data analysis, data processing, etc. in Python.

# Github
All of our lab's code should be continuously saved and updated on GitHub. This ensures smooth collaboration between lab members, and allows others outside the lab to access and use our tools if desired.

All code must be saved in our lab’s GitHub organization (see the Access section for instructions) in a folder with a **descriptive name**.

Below are the basic steps for uploading your code to GitHub:
1. **Create a Repository:**
Create a new repository under our lab’s GitHub. Use a descriptive name that reflects your project.

2. **Edit the README:**
Every repository should include a README.md file. Use this to describe:
- The purpose of the code
- How to get started (installation, required packages, etc.)
- Any relevant notes for usage or contribution
 
    This is your chance to make the repository user-friendly for collaborators and future lab members.

3. **Clone the Repository to the Lab Server:**
From the lab server, clone your repository using:

    ```git clone https://github.com/HerzLab/your-repository-name.git```

    (Replace your-repository-name with the actual name of your repo.)

4. **Add Your Files:**
Save your relevant files or Jupyter notebooks inside the cloned folder.

5. **Commit and Push Your Code:**
Navigate into the repository folder and run the following commands:

-  ```git add [NAME_OF_FILE]```

 -  ```git commit -m "Descriptive message"``` 
 (Describe what you changed or added)
 
- ```git push```                            # Push your changes to GitHub
6. **Authentication:** 
When pushing for the first time, you’ll likely be asked to log in. GitHub now requires personal access tokens instead of passwords.

    If you haven't created a token yet, follow [these instructions][1].

The next time you work on your code, and before you run the list of commends listed above, you will first need to
- ```git pull```   # Pull your changes 

Please watch the full tutorial for more detailed information about using git:
https://www.youtube.com/@BruskaTechologies


  [1]: https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/managing-your-personal-access-tokens#creating-a-personal-access-token-classic