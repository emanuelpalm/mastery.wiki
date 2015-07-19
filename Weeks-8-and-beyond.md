By this time we were mostly finished. The problems evolved around deployment.

Deploying Docker Images to Google Container Engine prooved more cumbersome than first anticipated. It was decided to switch from Docker to use Vagrant/Puppet instead for creating a virtual machine image containing all processes.

In the end we were able to use a Vagrant Plugin for Google Container Engine. The site will be live for another week or so at this url: ~~http://146.148.117.156/~~ (edit: the site is no longer live).