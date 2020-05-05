https://docs.microsoft.com/en-us/azure/storage/blobs/storage-blobs-introduction
* Azure Blob storage is an object storage solution for the cloud that is optimized for storing massive amounts of unstructured data (data is data that doesn't adhere to a particular data model or definition, such as text or binary data).

Blob storage is designed for:

1. Serving images or documents directly to a browser.
1. Storing files for distributed access.
1. Streaming video and audio.
1. Writing to log files.
1. Storing data for backup and restore, disaster recovery, and archiving.
1. Storing data for analysis by an on-premises or Azure-hosted service.

Three types of resources:

1. The storage account
1. A container in the storage account
1. A blob in a container
* within a blob in a container, there can be one of 3 types:
1. Block blobs store text and binary data, up to about 4.7 TB. Block blobs are made up of blocks of data that can be managed individually.
1. Append blobs are made up of blocks like block blobs, but are optimized for append operations. Append blobs are ideal for scenarios such as logging data from virtual machines.
1. Page blobs store random access files up to 8 TB in size. Page blobs store virtual hard drive (VHD) files and serve as disks for Azure virtual machines.

![Visual for Blobs](https://docs.microsoft.com/en-us/azure/storage/blobs/media/storage-blobs-introduction/blob1.png)

https://azure.microsoft.com/en-us/services/storage/blobs/