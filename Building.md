```
export MACHINE=apq8096
```

```
oe-pro/poky$ . ./oe-init-build-env
```

```
bitbake -c cleanall linux-quic
bitbake linux-quic
./tmp-glibc/deploy/images/apq8096/apq8096-boot.img
```

```
oe-pro/poky/build$ bitbake -c listtasks linux-quic
Loading cache: 100% |#######################################################| ETA:  00:00:00
Loaded 3441 entries from dependency cache.
NOTE: Resolving any missing task queue dependencies

Build Configuration:
BB_VERSION        = "1.28.0"
BUILD_SYS         = "x86_64-linux"
NATIVELSBSTRING   = "Ubuntu-18.04"
TARGET_SYS        = "aarch64-oe-linux"
MACHINE           = "apq8096"
DISTRO            = "msm"
DISTRO_VERSION    = "LE.UM.1.1.r1-07200-8x96.0"
TUNE_FEATURES     = "aarch64"
TARGET_FPU        = ""
PRODUCT           = "base"
VARIANT           = ""
meta-qti-gst      = "HEAD:b9ae85e597cd908fe4c7a031bf5e1aee261cde67"
meta-qti-data     = "HEAD:c6b6503d0abfc299b791f64080d1194d8f509338"
meta-qti-wlan     = "HEAD:453a56f3b3497f95be999849345daa1bb987b0d6"
meta-qti-display  = "HEAD:09360269fc22527ee4bca53291978c57cf653d57"
meta-qti-qmmf     = "HEAD:08982dcda711fe12a80e030bacda9205deb1d111"
meta-qti-audio    = "HEAD:689ba0032864b30947991d4f5913c5b5e7aa3aee"
meta-qti-location = "HEAD:d80b218af3babd84622d0b2bbf26c8f029f7ddd1"
meta-qti-ss-mgr   = "HEAD:2dc081bfcb4b59c5e6846cb564df5a59369417c3"
meta-qti-core     = "HEAD:750c6fd42c37fd25f4798d84cb8b70cdfc19ace0"
meta-qti-camera   = "HEAD:cffef79d2926b264003b1dd30b5cc143f0f830bf"
meta-qti-auto     = "HEAD:78a9492fed93233ab68d27c5bf3608d375741fda"
meta-qti-video    = "HEAD:9acfc58295ee8fe87602a74a0d6974ba60a83e18"
meta-qti-drones   = "HEAD:1828169180b26055a333aeb1a102441f9368e265"
meta-qti-bt       = "HEAD:248ac21be4a6c12bf19a6ee75d79325343e970b8"
meta-qti-bsp      = "jpldev/krait-all-devtree:7760485c203002ad33798c7c3fba7e08e8f25f82"
meta-ros          = "HEAD:55a8df60fa35e5046c542fad7974b933e03c1b91"
meta              = "jethro_18.04:1906ec482b60465d4fa1946582f03ec7a138ac49"
meta-selinux      = "HEAD:4c75d9cbcf1d75043c7c5ab315aa383d9b227510"
meta-qti-qsap     = "HEAD:f9e121feb55ebf9fabc4fba462c507327a7a7b93"

NOTE: Preparing RunQueue
NOTE: Executing RunQueue Tasks
do_build                       Default task for a recipe - depends on all other normal tasks required to 'build' a recipe
do_bundle_initramfs            Combines an initial ramdisk image and kernel together to form a single image
do_checkuri                    Validates the SRC_URI value
do_checkuriall                 Validates the SRC_URI value for all recipes required to build a target
do_clean                       Removes all output files for a target
do_cleanall                    Removes all output files, shared state cache, and downloaded source files for a target
do_cleansstate                 Removes all output files and shared state cache for a target
do_compile                     Compiles the source in the compilation directory
do_compile_kernelmodules       Compiles loadable modules for the Linux kernel
do_configure                   Configures the source by enabling and disabling any build-time and configuration options for the software being built
do_copy_vmlinux                
do_deploy                      Writes deployable output files to the deploy directory
do_deploy_setscene             Writes deployable output files to the deploy directory (setscene version)
do_devpyshell                  Starts an interactive Python shell for development/debugging
do_devshell                    Starts a shell with the environment set up for development/debugging
do_diffconfig                  Compares the old and new config files after running do_menuconfig for the kernel
do_fetch                       Fetches the source code
do_fetchall                    Fetches all remote sources required to build a target
do_install                     Copies files from the compilation directory to a holding area
do_listtasks                   Lists all defined tasks for a target
do_menuconfig                  Runs 'make menuconfig' for the kernel
do_package                     Analyzes the content of the holding area and splits it into subsets based on available packages and files
do_package_qa                  Runs QA checks on packaged files
do_package_qa_setscene         Runs QA checks on packaged files (setscene version)
do_package_setscene            Analyzes the content of the holding area and splits it into subsets based on available packages and files (setscene version)
do_package_write_ipk           Creates the actual IPK packages and places them in the Package Feed area
do_package_write_ipk_setscene  Creates the actual IPK packages and places them in the Package Feed area (setscene version)
do_packagedata                 Creates package metadata used by the build system to generate the final packages
do_packagedata_setscene        Creates package metadata used by the build system to generate the final packages (setscene version)
do_patch                       Locates patch files and applies them to the source code
do_populate_lic                Writes license information for the recipe that is collected later when the image is constructed
do_populate_lic_setscene       Writes license information for the recipe that is collected later when the image is constructed (setscene version)
do_populate_sysroot            Copies a subset of files installed by do_install into the sysroot in order to make them available to other recipes
do_populate_sysroot_setscene   Copies a subset of files installed by do_install into the sysroot in order to make them available to other recipes (setscene version)
do_recipe_sanity               
do_recipe_sanity_all           
do_savedefconfig               Creates a minimal Linux kernel configuration file
do_shared_workdir              
do_shared_workdir_setscene      (setscene version)
do_sizecheck                   Checks the size of the kernel image against KERNEL_IMAGE_MAXSIZE (if set)
do_strip                       Strips unneeded sections out of the Linux kernel image
do_uboot_mkimage               Creates a uImage file from the kernel for the U-Boot bootloader
do_unpack                      Unpacks the source code into a working directory
```