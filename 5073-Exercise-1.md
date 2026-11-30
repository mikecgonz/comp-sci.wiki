# Exercise README

## Introduction

This set of demos and lab goes along with the coursera course: Network Principles in Practice: Linux. You are welcome to run this code and I try to make it as self explanatory as possible, but some of the explanation will be in the videos for the course.

NOTE: Mac M1/M2 users should refer to the guidance [here](https://github.com/eric-keller/npp-linux-01-intro/blob/main/mac-arm/README.md)

## Vagrantfile

A Vagrantfile is provided that will create a Ubuntu 22.04 VM, and install the needed software on the VM.

This was tested using vagrant VirtualBox running on Windows 11.

`````` vagrant up ``````

Configure your ssh client with the following. I use [MobaXterm](https://mobaxterm.mobatek.net/). Hostname/IP address: 127.0.0.1 Port number: 2222 Username: vagrant Private Key: <path/to/private_key> Note: you’ll want x11 forwarding on

To get the location of the private key:

`````` vagrant ssh-config ``````

When you want to stop the VM, you can either run vagrant suspend to save the state so you can resume it later with vagrant up, or vagrant halt to shut the VM down.

## Module 1 demos (demo1, demo2, demo3)

Module 1 provides an introduction to Linux networking - so, the material provided will introduce the lab environment, some of the tools we'll use (tshark, scapy), and do some preliminary configuration where we'll set up a bridge in Linux.

## Lab (lab1)

This is the material provided for the coursera course. A description of the lab and a script to run your solution and package up a submission are provided.

## License

For all files in this repo, we follow the MIT license. See LICENSE file.

# Lab 1 Readme

## Lab Instructions

In this lab you need to create a bridge for the provided containerlab topology. Note - this is the same topology that we used for demo1 and demo2, but different than what was used demo3 (where we demoed creating a bridge).

Put all of your commands in do-lab.sh

## Provided

4node-part1.clab.yml - the containerlab configuration file

do-lab.sh - where to put all of your commands to perform the lab

provided/capture_submission.sh - when you are ready to submit, run this. (more details below under How to Submit)

provided/change_mac_addrs.sh - a convenience script to set the MAC addresses of all interfaces so we're all consistent.

provided/make_aliases.sh - source this file for the convience of aliases for each node.

provided/make_dirs.sh - a convience script to create the directories that match what is expected in the containerlab config (binds for each node)

provided/onepkt.py - a scapy script to craft and send single packet. Note, it is different than what was provided in demo3. It hard codes the MAC addresses for each host, allowing the hostname to be specified as the source/dest. See below.

# onepkt.py

Usage:
``````
onepkt.py <from> <to> <msg>
    where <from> is one of host1, host2, host3, host4
           <to> is one of host1, host2, host3, host4, all_hosts
           <msg> is unique identifier for this message”""
``````

So, as an example, to send from host1 to host2.
``````
docker exec clab-lab1-part1-host1 /lab-folder/onepkt.py host1 host2 test-pkt1
``````

## How to submit

The script capture_submission.sh will run a bunch of stuff, and create a directory submission where it will put output, and then tar and gzip that directory up (into a file submission.tgz). The submission.tgz is what you will upload to coursera.

Run it from the lab1/part1 directory of the repo (/lab1/part1).
``````
./provided/capture_submission.sh
``````

It will first check if the needed directories and do-lab.sh files exist.

It will then run sudo containerlab deploy

It then runs provided/change_mac_addrs.sh

It then runs ./do-lab.sh (the file with the lab solution)

It then runs tshark in each host, copies onepkt.py to each host, and then a set of test cases. View capture_submission.sh to see the test cases it runs.

It will then run sudo containerlab destroy to clean it up, copy the output to the submission folder, and create the submission tgz.

To re-run it, you may need to delete the previous submission directory.

# Troubleshooting and Common Issues

* This lab should not require any modifications to capture_submission.sh.
* You will execute capture_submission.sh which will then execute do-lab.sh. You should not need to re-implement any part of capture_submission.sh within do-lab.sh.
* capture_submission.sh will deploy and destroy the containerlab topology itself. The containerlab should not be running prior to running capture_submission.sh.
* Successful execution of capture_submission.sh and generation of submission.tgz does not mean your lab configuration is correct. If you receive a 0 and/or error from the grader, validate that your bridge configuration is correct and that packets are able to be sent and received between your containerlab hosts. Also, if the pcap files in your submission are 0 bytes in size, this is indicative of an error in your configuration.
* When executing capture_submission.sh, if you see an error similar to the following, make sure you have not manually copied onepkt.py to the host folder(s). Let the script do that for you to avoid permission issues.

`````` OCI runtime exec failed: exec failed: unable to start container process: exec: "/lab-folder/onepkt.py": permission denied: unknown ``````

# License

See LICENSE file in root directory. MIT license. Must include attribution to Eric Keller.