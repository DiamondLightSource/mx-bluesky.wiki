**Remember to discuss any new deployments with the appropriate beamline scientist. **

The `/deploy/deploy_mxbluesky.py` script will deploy the latest Hyperion version to a specified beamline. Deployments live in `/dls_sw/ixx/software/bluesky/mx_bluesky_vXXX`. To do a new deployment you should run the deploy script from your mx_bluesky dev environment with e.g.

`python ./deploy/deploy_mxbluesky.py i24`


Note. When deploying to I24 for serial crystallography, remember to also [deploy the edm screens](https://github.com/DiamondLightSource/mx_bluesky/wiki/Serial-Crystallography-on-I24#deploying-a-local-version-of-the-edm-screens) once the script has run.


If you want to test the script you can run:

`python ./deploy/deploy_mxbluesky.py dev --dev-path /your-path/`

and a released version will be put in `/your-path/mxbluesky_release_test`.