# Welcome to the linux-build wiki!

## How to get started with the linix-build system

To use this system as intended, you will need a Jenkins install to manage the build, one or more machines or slaves to do the actual builds. The build slaves will need to be running docker (make sure the jenkins user is in the docker group) and be bin_fmt enabled in order to run armhf/aarch64 code on a x86/64 platform. There are also a few things you need to configure on Jenkins.

## Configuring Jenkins

Plugins
* AnsiColor

Environment
* GITHUB_TOKEN

Pipeline Settings
* Parameters as noted at the top of the Jenkinsfile