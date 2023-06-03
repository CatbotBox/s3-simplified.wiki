# S3 Simplified Concepts

This S3 handler package uses the AWS S3 SDK to provide a simplified interface for working with S3 buckets and objects.

It simplifies the original SDK by providing a more intuitive interface for common operations, such as creating,
deleting, and listing buckets and objects. It also provides a simplified interface for uploading, downloading, and
deleting objects.

These are then split and organised into their key concepts:

| Concept                 | Description                                                                                                                                                                                                                                                                                                                             |
|-------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| [Buckets](Concepts_Buckets.md)   | A bucket is a container that holds [objects](Concepts_Objects.md), which are the fundamental units of data storage in S3. Think of a bucket as a top-level folder or directory where you can store and organize your files, documents, images, videos, or any other type of data.                                                                |
| [Regions](Concepts_Regions.md)   | A region is a geographical area where buckets are stored. You can choose the region where buckets are stored. The region contains methods that you can use to create, destroy, and access the buckets.                                                                                                                                  |
| [Objects](Concepts_Objects.md)   | An object is a file or piece of data stored in S3. Objects are the fundamental units of data storage in S3. Objects are stored in buckets, which act as a top-level folder or directory.                                                                                                                                                |
| [Keys](Concepts_Keys.md)         | A key is a unique identifier assigned to each [objects](Concepts_Objects.md) within a bucket. It represents the path and name of the object within the bucket's namespace. The key is used to locate, retrieve, update, and delete objects.                                                                                                      |
| [Metadata](Concepts_Metadata.md) | Metadata refers to additional information associated with an [objects](Concepts_Objects.md) stored in a bucket. It provides details and attributes about the object, such as its characteristics, properties, or descriptive information. Metadata is stored as key-value pairs and can be used to add context and facilitate object management. |
