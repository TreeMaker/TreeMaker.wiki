A Docker image which contains the TreeMaker setup has been created. This image will allow to a reproducible setup and the ability to use TreeMaker as a ServiceX transformer. The container is built upon the [cms-cvmfs-docker:light](https://hub.docker.com/repository/docker/aperloff/cms-cvmfs-docker) image, which is itself built upon a [Scientific Linux 7](https://hub.docker.com/r/scientificlinux/sl) image.

| **Current CI Status** | **Docker Registry** |
| :---                  | :---                |
| ![Docker Image CI](https://github.com/aperloff/TreeMaker/workflows/Docker%20Image%20CI/badge.svg) | [link](https://hub.docker.com/repository/docker/treemaker/treemaker) |

A non-exhaustive list of features of this image are as follows:
1. Based on [Scientific Linux 7](https://hub.docker.com/r/scientificlinux/sl)
2. Capable of mounting multiple CernVM File System (CVMFS) directories:
   1. cms.cern.ch
   2. cms-ib.cern.ch
   3. oasis.opensciencegrid.org
   4. cms-lpc.opensciencegrid.org
   5. sft.cern.ch
   6. cms-bril.cern.ch
   7. cms-opendata-conddb.cern.ch
3. The ability to set the UID and GID of the `cmsuser` inside the container
4. [setup.sh](https://github.com/aperloff/TreeMaker/blob/Run2_2017/setup.sh) has been run within /home/cmsuser/, setting up a CMSSW_10_2_21 release and all of the associated TreeMaker software
5. There are two versions of the image:
   - The CVMFS cache has been cleared (tag: latest)
   - The CVMFS cache contains the pieces needed to run an integration test (tag: cached)

Here you will find a minimal set of instructions on how to run a container. This is not meant to be an exhaustive list of directions for every computer setup and use-case.

1. Pull the most recent image:
```bash
docker pull treemaker/treemaker:latest
```
2. Run a docker container using this image:
```bash
docker run --rm -it -P --device /dev/fuse --cap-add SYS_ADMIN -e CVMFS_MOUNTS="cms.cern.ch oasis.opensciencegrid.org" -e MY_UID=`id -u` -e MY_GID=`id -g` -v ~/.globus/:/home/cmsuser/.globus/ --name treemaker treemaker/treemaker:latest
```
You can omit the `MY_UID` and `MY_GID` parts if you don't care about the UID and GID of the user in the container. You can omit the `.globus` mount if the grid proxy will be provided by some other method. If you will be providing the grid proxy without using `voms-proxy-init`, then it is likely you can omit the `oasis.opensciencegrid.org` CVMFS mount.
3. Setup the CMSSW environment:
```bash
cd CMSSW_10_2_21/src/
cmsenv
```
Depending upon your setup, you may need to get a grid proxy. Assuming you have setup your `~/.globus/` folder with the necessary files and permissions you can use the following command:
```bash
voms-proxy-init
```
4. Run the integration test:
```bash
cd TreeMaker/Production/test
python unitTest.py test=15 run=True
```
