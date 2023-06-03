# S3 Library Configuration

This document provides an overview of the S3 library configuration interfaces and their properties in a more beginner-friendly order.

## UserConfig

The `UserConfig` interface represents the user configuration for the S3 library.

It extends the [`RequiredConfig`](#requiredconfig) and [`CredentialsConfig`](#credentialsconfig) interfaces, and also includes optional properties from [`OptionalConfig`](#optionalconfig).
```typescript
interface UserConfig extends RequiredConfig, CredentialsConfig, Partial<OptionalConfig> {
}
```

## RequiredConfig

The `RequiredConfig` interface represents the required configuration for the S3 library.
```typescript
export interface RequiredConfig {
region: Regions,
}
```

### Properties

- `region`: The AWS region to fetch the bucket from. See [`Regions`](../types.md#Region).

## CredentialsConfig

```typescript
export interface CredentialsConfig {
    accessKey: AccessKey,
}
```

The `CredentialsConfig` interface represents the credentials configuration for the S3 library.

### Properties

- `accessKey`: The access key and secret access key of the AWS account.


## OptionalConfig

The `OptionalConfig` interface represents the optional configuration for the S3 library.

### Properties

- `signedUrl`: The settings for signed URLs.
- `objectCreation`: The object creation configuration.

## AccessKey

The `AccessKey` interface represents the AWS account access keys.

```typescript
interface AccessKey {
    id: string,
    secret: string,
}
```
### Properties

- `id`: The AWS account access key ID.
- `secret`: The AWS account secret access key.


## Config

The `Config` interface represents the complete configuration for the S3 library.

## MultiPartUploadConfig

The `MultiPartUploadConfig` interface represents the settings for multipart uploads.

### Properties

- `maxPartSize`: The maximum size of each part in bytes.
- `enabledThreshold`: The threshold for when to use multipart upload instead of the regular upload.

## ObjectCreationConfig

The `ObjectCreationConfig` interface represents the object creation configuration for the S3 library.

### Properties

- `appendFileTypeToKey`: Whether to append the file type to the key (e.g., if the key is "test" and the file type is "png", the key will be "test.png"). This allows setting the content type of the file in AWS directly without having to look at the metadata. This affects only new uploads, not existing ones.
- `multiPartUpload`: The settings for multipart upload.

## SignedUrlConfig

The `SignedUrlConfig` interface represents the settings for signed URLs.

### Properties

- `expiration`: The expiration time of the signed URL in seconds.
