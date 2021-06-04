To build a new scanner image:
- Get access to a Centos 8 or RHEL 8 machine
- Install podman
- clone this repository
- `cd /pipelines/scanning/images/scanner`
- Edit build-local.sh and change the LABEL accordingly.
- `./build-local.sh`
- The output image is: `icp4apps/scanner:latest`
- Determine a new tag for a new release, for example,  `1.3.5-rc1`
- Push the images to docker hub:
  ```
  podman login docker.io -u <user> -p <pass>
  podman tag icp4apps/scanner:latest icp4apps/scanner:1.3.5-rc1
  podman push icp4apps/scanner:latest
  podman push icp4apps/scanner:1.3.5-rc1
  ```
- Create a new release `1.3.5-rc1`

## Build issues

Resolved Build issues:
- This solution was hand patched when building icp4apps/scanner:1.3.5: https://access.redhat.com/solutions/6079011. It's not expected to be needed for a future version of UBI image.