Welcome to the **criu-het** (CRIUHET) wiki!

The goal of **CRIUHET** is to implement **process migration among different ISA CPUs** completely in userspace, without any Linux kernel patch (which is required instead by other projects, e.g., Popcorn Linux). 
**CRIUHET** runs on bare metal or on virtual machines. More important, it is very easy to deploy!

Few instructions can be found at [https://github.com/systems-nuts/criu-het](https://github.com/systems-nuts/criu-het), this Wiki provides detailed instructions about how to setup **CRIUHET** and how to create applications that can be used migrated among CPUs of diverse ISA by **CRIUHET**.

**CRIUHET** is the result of a collaboration between different groups (systems-nuts/Stevens and SSRG/VT).

# Overview
[[Build your own VM|Build Your Own VM]] page explains how to build two virtual machines (VMs), one x86_64 and one aarch64. Although **CRIUHET** can be tested on bare-metal, someone may prefer to use VMs, creating the VMs is optional. The [[CRIUHET Installation|CRIUHET Installation]] page explains how to install **CRIUHET**, on VMs or on two real-machines - there is no actual difference in the procedure.

There are two examples, namely [[Hello-World|Hello-World]] and [[Redis Server|Redis Server]]. For each example, the instructions guide you through the various steps for migration (eventually using scripts).
The scripts are available at [Popcorn-Tutorial-NonDocker-Migration](https://github.com/systems-nuts/hcontainer-tutorial/tree/master/non-docker-migration) along with other scripts, including [CRIUHET-live_migration](https://github.com/systems-nuts/hcontainer-tutorial/tree/master/live-migration) and [Docker_migration](https://github.com/systems-nuts/hcontainer-tutorial/blob/master/README.md).
To compile an executable to make it amenable of heterogeneous-ISA CPU migration it is necessary to use the [Popcorn Linux Compiler Framework](https://github.com/systems-nuts/popcorn-compiler/tree/criu) branch *criu* -- any other branch will just not work.

Available Wiki pages:
- Setup
  - [[Build your own VM|Build Your Own VM]] (optional)
  - [[CRIUHET Installation|CRIUHET Installation]]
- Checkpoint/restore Migration Examples
  - [[Hello-World|Hello-World]]
  - [[Redis Server|Redis Server]]
- Live-migration Example(s)
  - [[Redis Server (Live-migration)|Redis Server Live Migration]]
- **Cloud** Checkpoint/restore Migration Example(s)
  - [Redis Server Migration On AWS](https://github.com/systems-nuts/hcontainer-redis-aws)

# H-Container

**CRIUHET** is one of the main components of the [H-Container project](https://github.com/systems-nuts/hcontainer-tutorial/wiki). H-Container uses **CRIUHET** together with Docker to enable Heterogeneous-ISA deployments and migration.

- [H-Container Project](https://github.com/systems-nuts/hcontainer-tutorial/wiki) introduction and tutorial
- [H-Container Tutorial](https://github.com/systems-nuts/hcontainer-tutorial) based on Docker 
- H-Container Tutorial based on Docker video on [Popcorn Linux YouTube channel](https://www.youtube.com/watch?v=Gj9L169hg50)

# Additional Material
- H-Container [paper](https://dl.acm.org/doi/10.1145/3381052.3381321) accepted at VEE 2020 conference 
- H-Container paper presentation [video](https://www.youtube.com/watch?v=H0cKvYV9O4s) at VEE 2020 conference 
