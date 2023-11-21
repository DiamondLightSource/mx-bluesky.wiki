## Serial Crystallography on I24
For a closer look at the ongoing work: [I24ssx board](https://github.com/orgs/DiamondLightSource/projects/10/views/2) 

Work Ongoing | Rough Timeline
|:------------|---------:|
| Tidy up original code and add some tests | Summer 23 |
| Generic deployment for edm screens | Summer 23 |
| Deploy a first version of MX_BLUESKY with the current iteration - tested on the beamline - of the serial tools. Set up a `module load` that they can use it for ssx data collections. | Nov. 23 |
| Permissions issues - run as a service | Dec. 23 | 
| Start sending logs to graylog | Nov. 23 |
| Come up with a first parameter model | 1st Dec 23 |
| Set up a first bluesky plan to move the detector stage and set up the detector in use | 15th Nov. 23 |
| Create an Ophyd device for for the pmac and use it to move the chip stages | 1st Dec. 23 |
| Use a plan to find the fiducials | 15th Dec. 23 |
| Start using Ophyd devices for the set up tasks - eg. zebra | 15th Dec. 23 |
| Create an Ophyd device for the Pilatus detector and use it, along with the Eiger device, to collect data | Jan. 24 |
| Extruder collections using bluesky | Feb. 24 |
| Chip collections using bluesky | Jan./Feb. 24 |
| Document how to set up the current visit, deploy the edm screens and run a simple collection | Ongoing |