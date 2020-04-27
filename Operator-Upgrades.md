## Upgrading the Pravega Operator

Triggering the Upgrade
Pravega operator can be upgraded by modifying the image tag using kubectl edit, patch or apply..

`$ kubectl edit <operator deployment name>`

Till Operator version **0.4.x** only minor version upgrades were supported e.g. **0.4.0 -> 0.4.1**. 
Starting Operator version 0.4.3 we also support major version upgrades for Pravega Operator **0.4.3 --> 0.5.0**

## Upgrading from 0.4.x to 0.5.0

What changes between 0.4.x to 0.5.0 ?

