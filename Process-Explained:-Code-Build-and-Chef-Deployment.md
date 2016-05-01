![Process of code build and deployment](https://raw.githubusercontent.com/DennyZhang/devops_public/master/images/process_build_deploy.png)

Code Build Process
==================
Usually we use BuildMDMRepo Jenkins job to do code build.

The Jenkins job will upload built package to local artifact repo, which is actually a vhost of apache.

The job will copy generated packages from somewhere under $working_dir to /var/www/repo/${branch_name}

Chef Deployment
===============
Deployment code will download generated packages from http://$repo_ip/{branch_name}/... to target machines.