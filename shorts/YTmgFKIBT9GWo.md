# 🤷‍♂️ How Much Disk Space Does a Linux VM Need for Containers?

Explains why a Linux virtual machine is given 100 GB of disk space instead of the usual 20 GB default. Running containers with tools such as Minikube, Docker and Podman quickly runs into disk limits, while 20 GB is otherwise plenty. Also recommends disk storage that grows incrementally.

100 GB. Enough to do container stuff.

`#linux #virtualmachine #containers #docker #podman #minikube #techjobs #vm #storage`

## Category

Education

## Kind

short

## Transcription

[00:00:00] all right how much disk space do you need for your linux virtual machine i put 100 gigabytes
[00:00:06] the default is usually 20. the reason i put 100 is because we are going to be using
[00:00:14] uh disk storage by the way don't do the one do the one where it incrementally grows
[00:00:19] um and we'll go through that whole thing but the reason that it's 100 is because we are going to be
[00:00:25] doing container stuff. The reason we're using a virtual machine at all is so that you can run
[00:00:31] things like Minikube and Docker and, and, and all, you know, Podman and all of the tools for
[00:00:37] doing containerization and playing around with containers. As soon as you start doing any amount
[00:00:42] of containers inside of a virtual machine, you start to run into the disk space limitations.
[00:00:52] Otherwise, I would normally say 20 gigabytes is plenty for a virtual machine.
