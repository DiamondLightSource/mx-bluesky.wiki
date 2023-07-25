### Development Environment

- Clone this repo `git@github.com:DiamondLightSource/mx_bluesky.git`
- To install a `dev` environment run `./dls_dev_setup.sh`. Note that this will also clone and install a local version of `dodal`, as the `mx_bluesky` package makes use of the devices instantiated there.

The recommended IDE is vscode, and a workspace which includes dodal has been set up in the repo. This can be used on a DLS machine as follows:

```
cd /path/to/mx_bluesky
module load vscode
code ./.vscode/mx_bluesky.code-workspace
```