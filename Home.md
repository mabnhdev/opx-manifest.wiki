# Building An OPX Snap For 'dell-vm'

The following procedure should be performed on a Ubuntu Desktop system.  The procedure has been tested on Ubuntu Xenial.

    mkdir opx
    cd snap
    repo init -u https://github.com/mabnhdev/opx-manifest.git -b snap
    repo sync
    opx-build/scripts/opx_build all
    cd opx-build-snap
    ln -s snapcraft-dell-vm.yaml snapcraft.yaml
    snapcraft clean && snapcraft


