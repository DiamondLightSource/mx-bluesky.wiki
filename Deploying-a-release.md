**Remember to discuss any new deployments with the appropriate beamline scientist.**

The `/deploy/deploy_mxbluesky.py` script will deploy the latest Hyperion version to a specified beamline. Deployments live in `/dls_sw/ixx/software/bluesky/mx_bluesky_vXXX`. To do a new deployment you should run the deploy script from your mx_bluesky dev environment with e.g.

`python ./deploy/deploy_mxbluesky.py i24`


If you want to test the script you can run:

`python ./deploy/deploy_mxbluesky.py dev --dev-path /your-path/`

and a released version will be put in `/your-path/mxbluesky_release_test`.


**Note.** When deploying on I24, the edm screens for serial crystallography will be deployed automatically along with the mx_bluesky release. 
When running a `dev` deployment instead, [this script](https://github.com/DiamondLightSource/mx_bluesky/wiki/Serial-Crystallography-on-I24#deploying-a-local-version-of-the-edm-screens) will also need to be run to get the latest version of the screens.