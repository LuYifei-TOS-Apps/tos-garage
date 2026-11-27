# Garage S3 for TOS privacy policy

Garage receives the object contents, names, metadata, and authentication details provided by your S3 clients. It stores objects and metadata in the NAS app-data directory. The directory also contains the private node configuration and credentials created by the administrator. Local service logs can include requests and errors.

Your NAS administrator controls the endpoint, access keys, bucket permissions, backups, and retention. Use S3 client or administrator commands to remove objects and revoke keys. Remove saved app data and backups according to your retention policy.

Docker Hub receives normal image pull and network metadata when the NAS downloads the upstream images. The packages run the object store on your NAS. The package maintainer does not receive objects or credentials. Omit private data from support reports.
