The quick-start guide will assume that the user has certain accounts and has performed some standard setup procedures. The list of necessary accounts is:
1. CERN Nice
2. CMS Hypernews
3. Fermilab LPC with 'lpcsusyhad' EOS group access
4. GitHub
5. CMS Connect (optional)

In addition, the user is expected to ...
1. be registered in the CMS VO
2. have a CERN grid certificate
3. have installed said certificate on whatever server from which they plan to submit jobs (i.e. CMS Connect)
4. have uploaded an ssh key from the working server (i.e .CMS Connect) to GitHub
5. make sure you have permission to write to the lpcsusyhad FNAL EOS area. To do so, run the following command:
```bash
crab checkwrite --site=T3_US_FNALLPC --lfn=/store/group/lpcsusyhad
```
If this does not run successfully, then you may have to make a request to map your grid certificate to FNAL. You can find directions on how to do this [here](https://uscms.org/uscms_at_work/computing/LPC/usingEOSAtLPC.shtml#checkEOS).

People who have been working on CMS for a while will have most of this setup already. Everyone else should follow the applicable directions in 'Account Procurement' section of the wiki.

There are some CMS Connect specific setup procedures:
1. Make sure you have loaded your grid certificate onto login.uscms.org
2. Make sure the file `~/.ciconnect/defaultproject` exists and that it contains the project associated to your institute. For instance, a person working at CU Boulder would list `cms.org.colorado`. An alternate project could be `cms.org.connect`. in some cases you may need to make the `~/.ciconnect` folder.
3. Please add the following line in your .bashrc file:
```bash
export X509_USER_PROXY=$HOME/tmp/x509up
```
Then run the following commands:
```bash
source ~/.bashrc
mkdir ~/tmp
voms-proxy-init -voms cms --valid 168:00
```