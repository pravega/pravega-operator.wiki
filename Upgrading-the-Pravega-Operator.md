# Supported Upgrade Paths
Till Operator version **0.4.x** only minor version upgrades are supported e.g. **0.4.0 -> 0.4.1**. 
Starting Operator version 0.4.3 we also support major version upgrades for Pravega Operator 
**0.4.3 --> 0.5.0** and 
**0.4.4 -->0.5.0**

# Upgrade Guide

## Upgrading till 0.4.4
Till version 0.4.4, Pravega operator can be upgraded by modifying the image tag using kubectl edit, patch or apply..
`$ kubectl edit <operator deployment name>`

The upgrade is handled by Kubernetes and results in a new operator pod being created and he old one being terminated.

## Upgrading from 0.4.x to 0.5.0

### What changed between 0.4.x to 0.5.0 ?
A lot has changed between operator version _0.4.x_ and _0.5.0_. 
Here is a list of changes with their impact:
1. The Pravega Cluster CRD: 
Pravega CRD is at version `v1alpha1` till operator `0.4.4` and Bookkeeper is part of the Pravega CRD.
Starting version `0.5.0`, Pravega Cluster CRD does not include Bookkeeper and includes only Controller and Segment Store. Bookkeeper is moved out and is now a prerequisite for Pravega deployment.
It can be installed separately either using [Bookkeeper-Operator](https://github.com/pravega/bookkeeper-operator) or some other means.

2. Conversion from CR version v1alpha1 to v1beta1
Since operator versions till `0.4.4`, watch a Pravega CR object at version `v1alpha1`, when upgrading to Operator version `0.5.0` it is necessary to migrate the Pravega CR object from the old version `v1alpha1`[with Bookkeeper] to the new version `v1beta1`[without Bookkeeper]. 
This is done by a "Conversion Webhook" that gets triggered automatically when user moves to the 0.5.x version of the Operator from a 0.4.x version.
The Conversion Webhook is part of Pravega Operator code (starting release 0.5.0-rc1) and it does the following:
a. 

3. Addition on OpenAPIV3Schema Validation
4. Controller Runtime Upgrade


### Triggering the upgrade
