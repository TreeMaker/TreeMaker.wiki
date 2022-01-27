1. Log into CMS Connect and go to your working area (replace [username] with your CMS Connect username):
```bash
ssh [username]@login-el7.uscms.org
cd /local-scratch/`whoami`/CMSSW_10_6_29_patch1/src/
cmsenv
cd TreeMaker/Production/test
```

2. Setup for job submission:
```bash
./lnbatch.sh myProd
unlink myProd/CACHEDIR.TAG
cp condorSub/CACHEDIR.TAG myProd/
cd myProd
cp /scratch/jhiltbrand/assignmentsV20/`whoami`/.prodconfig .
ln -s $CMSSW_BASE/src/Condor/Production/python/manageJobs.py .
python $CMSSW_BASE/src/Condor/Production/python/cacheAll.py
```

3. Copy and edit a global configuration file:
```bash
cp /scratch/jhiltbrand/.prodconfig ~/.prodconfig
```
Edit the file to contain your username rather than `jhiltbrand`.

4. Get a grid proxy (lasts for 7 days by default, then you must renew it), make a CMSSW tarball, and copy it to EOS:
```bash
./checkVomsTar.sh -i root://cmseos.fnal.gov//store/user/lpcsusyhad/SusyRA2Analysis2015/Run2ProductionV20/`whoami`
```

5. Prepare and submit the assigned jobs:
```bash
python submitJobs.py -p -o root://cmseos.fnal.gov//store/user/lpcsusyhad/SusyRA2Analysis2015/Run2ProductionV20 -k --cpus 4 -t root://cmseos.fnal.gov//store/user/lpcsusyhad/SusyRA2Analysis2015/Run2ProductionV20/`whoami`/ --no-queue-arg
python submitJobs.py -s -o root://cmseos.fnal.gov//store/user/lpcsusyhad/SusyRA2Analysis2015/Run2ProductionV20 -k --cpus 4 -t root://cmseos.fnal.gov//store/user/lpcsusyhad/SusyRA2Analysis2015/Run2ProductionV20/`whoami`/ --no-queue-arg
```
Submitting jobs on CMS Connect may be slow. Do not worry if it takes longer than you expect.