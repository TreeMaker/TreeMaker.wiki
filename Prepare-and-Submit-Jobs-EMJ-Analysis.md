1. Log into CMS Connect and go to your working area (replace [username] with your CMS Connect username):
```bash
ssh [username]@login-el7.uscms.org
cd /local-scratch/`whoami`/CMSSW_10_2_21/src/
cmsenv
cd TreeMaker/Production/test
```

2. Setup for job submission:
```bash
./lnbatch.sh myProd
cd myProd
cp /home/aperloff/assignmentsV18h/`whoami`/.prodconfig .
ln -s $CMSSW_BASE/src/Condor/Production/python/manageJobs.py .
python $CMSSW_BASE/src/Condor/Production/python/cacheAll.py
```

3. Copy and edit a global configuration file:
```bash
cp /home/aperloff/.prodconfig ~/.prodconfig
```
Edit the file to contain your username rather than `aperloff`.

4. Get a grid proxy (lasts for 7 days by default, then you must renew it), make a CMSSW tarball, and copy it to EOS:
```bash
./checkVomsTar.sh -i gsiftp://gridftp-hadoop.colorado.edu/mnt/hadoop/store/user/aperloff/ExoEMJAnalysis2020/Run2ProductionV18h/`whoami`
```

5. Prepare and submit the assigned jobs:
```bash
python submitJobs.py -p -o gsiftp://gridftp-hadoop.colorado.edu/mnt/hadoop/store/user/aperloff/ExoEMJAnalysis2020/Run2ProductionV18h/ -k --cpus 4 -t root://hepxrd01.colorado.edu:1094//store/user/aperloff/ExoEMJAnalysis2020/Run2ProductionV18h/`whoami`/ --no-queue-arg -f -A "emerging=True doPhotons=True deepAK8=False deepDoubleB=False doZinv=False nestedVectors=False splitLevel=99"
python submitJobs.py -s -o gsiftp://gridftp-hadoop.colorado.edu/mnt/hadoop/store/user/aperloff/ExoEMJAnalysis2020/Run2ProductionV18h/ -k --cpus 4 -t root://hepxrd01.colorado.edu:1094//store/user/aperloff/ExoEMJAnalysis2020/Run2ProductionV18h/`whoami`/ --no-queue-arg -f -A "emerging=True doPhotons=True deepAK8=False deepDoubleB=False doZinv=False nestedVectors=False splitLevel=99"
```
Submitting jobs on CMS Connect may be slow. Do not worry if it takes longer than you expect.