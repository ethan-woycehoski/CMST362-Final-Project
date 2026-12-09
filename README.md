# CMST362-Final-Project
## This repository contains important files for the CMSC 362 project by Ethan Woycehoski, Megan Seaman, Nevaeh Stiffey. 

### Project Overview
For our CMSC 362 final project, our team set up and tested an Apache HTTPS reverse proxy for eLabFTW and investigated a Slurm GPU allocation mismatch on IUP’s research cluster.

### eLabFTW files
Ethan Woycehoski worked on the eLabFTW HTTPS prototype and access testing. The `eLabFTW Files` directory includes:

1. [Investigation log](eLabFTW%20Files/investigation-log.md): How I tested the reverse proxy on AWS, found the existing service on the campus server, and set up Apache to reach it.
2. [Verification notes](eLabFTW%20Files/verification-notes.md): What worked on the campus network and what still needs to be verified.
3. [Apache reverse proxy example](eLabFTW%20Files/apache-proxy.example.conf): The main settings I used, with placeholder addresses and certificate paths.


### Included in the SLURM FILES directory are several text files obtained using various linux commands on the Zeus sever.
1. Slurmd and Slurmctld daemon logs from 10/22/26 and job 1521
2. Current slurm configuration
3. job 1622 details
4. mapping relations between nvidia-smi, slurm, UUID, and PCI
5. a proposed cgroup.conf file
6. changes to the slurm.conf file to accomodate the new cgroup.conf file
