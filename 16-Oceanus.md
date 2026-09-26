@[toc](Table of Contents )

# New Projects and IRBs

## Make the New Group
You will need to put in a ticket with IS&T for oceanus asking them to create a new group. The group should be named 

> HERZ_PROT_<protocol>

 where <protocol> is the name of the IRB protocol in all caps with underscores connecting words. For example, if the name of the protocol is "cool stuff" then the group should be named 

> HERZ_PROT_COOL_STUFF

The people in the group should be everyone on the IRB (you will have to ask them for their oceanus usernames).

## Setup Data Directory

You are going to set up the directory names based on the lab and IRB protocol for the project. For example, the <lab_folder> might be "herz" and the <protocol_folder> is "cool_stuff". Make sure the folders are lowercase names with underscores connecting words. The <group> will be the one set up before with IS&T

    cd /oceanus/collab/herz-lab/raw_data/<lab>
    mkdir <protocol_folder>
    chgrp <group> <protocol_folder>
    chmod g+rws <protocol_folder>
    setfacl -m g:<group>:rwX <protocol_folder>
    setfacl -m g:<group>:rwX <protocol_folder>
    
## Project changed IRBs

You should ask IS&T to recursively change the group of <protocol_folder> to the new <group> name.

# New Lab Member Setup
**TODO**

# Analyses on Oceanus

## Basic Scripts To Use

1. herzlab.sh
    - Brings you to the main herz-lab folder
1. slogin.sh
    - Opens a new interactive slurm session
    - Use this for testing anlyses
1. jupyter.sh
    - Starts a jupyterlab session for analyses
    - This is a little more complicated 

## Slurm

***Technical Definition*** - Slurm (Simple Linux Utility for Resource Management) is an open-source workload manager and job scheduler used to manage and allocate resources in computer clusters, especially for high-performance computing (HPC) and supercomputing environments. It's essentially a system that helps multiple users efficiently share and access the resources of a cluster, such as CPUs, memory, and GPUs.

***Simple Definition*** - The program you use so that you can run your analyses on the Oceanus server with up to 250GB of RAM and 64 cores while (likely) not screwing over other people trying to use the same server.
