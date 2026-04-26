Overview

This page provide's an overview of Abdul Rahman Alsabbagh's contribution to the MV Synchronome Final Project

Video Outline

See <TODO: insert link to video>

The video demonstrates:

Building the image
Flashing the image
Booting the image
SSHing into the image
Real-time frame capture, sequencer running on the image

My most difficult challenge when implementing this project were:

Challenge 1: Cross-Platform Yocto builds
Cross-Platform Yocto builds. Yocto requires a case-sensitive linux environment. I have a Mac. So I had to use docker container.

Challenge 2:
The only linux native system I had was an old dual core PC from 2014. It worked well but it was painfully slow. I used it to run the self-hosted runner as the Mac didn't work well as a self-hosted runner.

Challenge 3:
SSHing into an image with no provision is a challenge. No keys, no password. I had to change things to login with an empty password and root.

Lessons Learned

The most important topics I learned from this project were:

Lesson 1:
ROOTFS_POSTPROCESS_COMMAND is the right hook for image customization for things like host keys, sshd config, network config, and password resets all belong here rather than in a first-boot script. So that no different scripts would race at boot.

Lesson 2:
A proper Yocto recipe pays for itself. The sequencer program required mounting a disk on RAM. This was already baked into sycnrhonome_git.bb, if I hadn't done so, I would have had to SSH into the image every time and mount the disk before running the program.

Lesson 3:
Branch hygiene matters. Early failures were because of submodules pointing at old or outdated commits.
