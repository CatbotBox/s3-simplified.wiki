# Object Concepts

Objects are the fundamental units of storage. They represent the actual data that you
store within a [bucket](Concepts_Buckets.md). An object can be any file, document, image, video, or any other type of data that
you want to store and manage in S3.

Objects consist of the following:

- **Data**: The actual content or payload of the object. This can be any binary or textual data, such as the contents of
  a
  file or the bytes of an image. The maximum size of an object in S3 is 5 terabytes (TB).

- **Metadata**: Metadata is additional information associated with the object. It provides details about the object,
  such as
  its size, content type, creation date, and custom user-defined attributes. Metadata is stored as key-value pairs and
  can be used to add descriptive information or to facilitate object management.

- **Key**: A key is the unique identifier for an object within a bucket. Every object in a bucket has exactly one key.
  The key is a sequence of Unicode characters whose UTF-8 encoding is at most 1024 bytes long. Each object in a bucket
  has exactly one key. The combination of a region, bucket and key uniquely identify each object.

Objects are stored in buckets. You can use the bucket's methods to create, destroy, and access the objects. These
include the following common methods:

| Method              | Description                                                                                             |
|---------------------|---------------------------------------------------------------------------------------------------------|
| `createObject`      | Creates an S3 object from an S3ObjectBuilder.                                                           |
| `getOrCreateObject` | Creates an S3 object from an S3ObjectBuilder if it does not already exist.                              |
| `getObjectId`       | Calculates the object id for an S3ObjectBuilder. This id is hashed from the object's body and metadata. |
| `getObject`         | Retrieves an S3 object with the specified key.                                                          |
| `getObjects`        | Retrieves an array of S3 objects with the specified keys.                                               |
| `deleteObject`      | Deletes the S3 object with the specified key.                                                           |
| `deleteObjects`     | Deletes the S3 objects with the specified keys.                                                         |
| `listContent`       | Retrieves a list of all object keys in the bucket.                                                      |
| `contains`          | Determines if an S3 object with the specified key exists.                                               |
| `renameObject`      | Renames an S3 object with the specified key to a new key.                                               |
| `getAllObjects`     | Retrieves all S3 objects in the bucket.                                                                 |

It is worth noting that renaming an object is not an atomic operation. It is implemented as a copy followed by a delete.
This means that if the copy succeeds but the delete fails, you will have two objects with the same content. This is a
rare occurrence, but it is possible.

## Additional Resources
