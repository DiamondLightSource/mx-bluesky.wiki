### Development Environment

- Clone this repo `git@github.com:DiamondLightSource/mx_bluesky.git`
- To install a `dev` environment run `./dls_dev_setup.sh`. Note that this will also clone and install a local version of `dodal`, as the `mx_bluesky` package makes use of the devices instantiated there.

The recommended IDE is vscode, and a workspace which includes dodal has been set up in the repo. This can be used on a DLS machine as follows:

```
cd /path/to/mx_bluesky
module load vscode
code ./.vscode/mx_bluesky.code-workspace
```


### Supported Python versions

As a standard for the python versions to support, we should be matching the deprecation policy at [https://numpy.org/neps/nep-0029-deprecation_policy.html](https://numpy.org/neps/nep-0029-deprecation_policy.html). 

Currently supported versions are: 3.9, 3.10, 3.11.