# Key Concepts

A key is a unique identifier assigned to each [objects](Concepts_Objects.md) within a bucket. It represents the path and name of the object
within the bucket's namespace. The key is used to locate, retrieve, update, and delete objects.

A key acts as a logical file path or a unique name for an object. An [objects](Concepts_Objects.md) can only have a single key.

Keys can helps organize and categorize objects within a bucket, similar to how directories or folders structure files on
a file system. By using keys, you can create a hierarchy or folder-like structure to organize your objects within a
bucket.

By default, keys are automatically generated, but you can also specify your own key generation algorithm or just provide
a key when creating an object.

Keys cannot be changed after an [objects](Concepts_Objects.md) is created. If you want to change a key, you must re-upload the [objects](Concepts_Objects.md) with the
new key.
