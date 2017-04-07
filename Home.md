Welcome to the rollback-push wiki!


# Usage

```
cf blue-green-push application-to-replace -f path/to/new_manifest.yml
```
# Behavior

It includes these commands

```
cf rename application-to-replace application-to-replace-g1
cf push -f path/to/new_manifest.yml -n application-to-replace-staging
cf map-route application-to-replace xxxx.io (domain name) -n application-to-replace
cf unmap-route application-to-replace-v1 xxxx.io (domain name) -n application-to-replace
```
# Versioning

This tool leave maximum three versions for rollback.

```
application-to-replace (current)
application-to-replace-g1
application-to-replace-g2
```
If you deploy the new version, g2 will be removed. then current -> g1 and g1 -> g2.

