# Bucket Concepts

A **bucket** is a container that holds [objects](Concepts_Objects.md), which are the fundamental units
of data storage in S3. Think of a bucket as a top-level folder or directory where you can store and organize your files,
documents, images, videos, or any other type of data.

Collection of buckets are stored in a [region](Concepts_Regions.md), which is a geographical area. You can choose the region
where buckets are stored. The region contains methods that you can use to create, destroy, and access the buckets.
These include the following common methods:

| Method            | Description                                                                                                    |
|-------------------|----------------------------------------------------------------------------------------------------------------|
| createBucket      | Creates a new bucket with the given name.                                                                      |
| deleteBucket      | Deletes the bucket with the given name.                                                                        |
| listBuckets       | Lists all buckets.                                                                                             |
| getBucket         | Returns an S3BucketService object for the given bucket name.                                                   |
| getOrCreateBucket | Returns an S3BucketService object for the given bucket name. If the bucket does not exist, it will be created. |

A bucket name must be unique across all of a region's buckets, even those you don't own. You can use any name you like,
as long as it meets the bucket naming requirements. For more information,
see [Bucket Restrictions and Limitations](https://docs.aws.amazon.com/AmazonS3/latest/userguide/BucketRestrictions.html).

Buckets also cannot be nested. For example, you cannot create a bucket named `mybucket/childbucket`.

## Additional Resources

* [AWS S3 Bucket Naming Requirements](https://docs.aws.amazon.com/AmazonS3/latest/userguide/BucketRestrictions.html)
