# Setup

Setting up spack-manager is relatively simple.

The first step is to pick a location where you'd like to keep spack-manager. 
Since there will be a lot of building and installing you should pick a location with a reasonable amount of storage.

Once you know where it will be stored simply recursively clone spack-manager:

```
git clone --recursive https://github.com/psakievich/spack-manager
```

You will also need to set the `SPACK_MANAGER` environment variable so it points to this directory:
```
export SPACK_MANAGER=$(pwd)/spack-manager
```

Now source the start script:
```
source $SPACK_MANAGER/start.sh
```

That's it! Now you can start using spack-manager.

Additionally, there is a set of bash conveneince scripts in the repo that can also be helpful.
It is advised that you set the `SPACK_MANAGER` variable and source these scripts in your default bash setup (`bashrc` or `bash_profile`):

```
# Suggested additions to bashrc
export SPACK_MANAGER=/path/to/your/install
source ${SPACK_MANAGER}/scripts/useful_bash_functions.sh
```

Once you have those set you can just open a new shell and type `spack-start` to activate spack-manager.
Another very useful function is `quick-activate` which will run `spack-start` and activate an environment for you at the same time.  