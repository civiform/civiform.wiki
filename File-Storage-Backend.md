CiviForm currently supports file uploads using AWS S3 for two different use cases. This document will provide an overview of the classes and interfaces that are used to implement file upload.

## Use cases

CiviForm has two use cases for file upload, one for applicants and one for admins.

### Use case #1: Applicant file upload
Applicants can upload files in response to questions -- these questions have the `FILEUPLOAD` question type. Some programs may need a photo of an applicant's driver license or a PDF of their last electricity bill and the file upload question lets applicants upload those documents.

The applicant's files are *never* stored on the CiviForm server. Instead, they are sent directly to a CE's cloud storage provider and stored in a private bucket. Once the file is successfully uploaded to cloud storage, the cloud storage provider sends back the key that the file is stored under, and that key is stored in CiviForm's database to access at a later date.

We protect access to the file using [`StoredFileAcls.java`](https://github.com/civiform/civiform/blob/c57db49fb04ce0a5fa591be62cc8d6fb7a822903/server/app/auth/StoredFileAcls.java#L4), which only allows the file to be accessed by the applicant and by the program admins for the program that required the file. These ACLs are stored in the [`files` table](https://github.com/civiform/civiform/blob/c57db49fb04ce0a5fa591be62cc8d6fb7a822903/server/app/models/StoredFileModel.java#L5) and we check them before letting someone download the file.

### Use case #2: Program image file upload
The program cards that we show on the CiviForm homepage can optionally show an image to help users more quickly scan all the available programs to see which they might want to apply for. CiviForm admins are responsible for uploading those program images in the admin UI.

Like applicant files, the program images are *not* stored on the CiviForm server and are also sent directly to a CE's cloud storage provider. But unlike applicant files, the program images are stored in a **public** bucket because these images need to be displayed to anyone who visits the CiviForm homepage.

See https://github.com/civiform/civiform/issues/5676 for the Epic issue that tracked the program card images feature.

### Future file upload use cases

There are two other file upload use cases we've talked about implementing:
1. [Letting admins add images for specific questions](https://github.com/civiform/civiform/issues/979). This could be useful if we want to show an applicant where to find a certain piece of information on a document that they need for an application.
1. [Have admins upload their CiviForm logo](https://github.com/civiform/civiform/issues/3454) instead of using a simple link. This would let us enforce a stricter CORS policy.

## Implementation

### `StorageClient` interfaces

CiviForm needs to support different cloud storage providers (CSPs) for different CEs. We currently only support AWS, but we have supported Azure in the past and will need to support it in the future. We use a `StorageClient` interface that has a different implementation for each CSP. New controllers and views should depend on the `StorageClient` interface rather than one of its implementations.

In order to determine which `StorageClient` implementation to use at runtime, we use Guice for dependency injection. The `CloudStorageModule` Guice module reads in the `cloud.storage` property set in `application.conf`, and binds the corresponding implementation to the implementation. For more info on how this works, see the [Guice documentation on bindings](https://github.com/google/guice/wiki/Bindings).

We actually have two `StorageClient` interfaces: One to access the private bucket, where applicant files are stored, and another to access the public bucket, where program images are stored. We never want to store applicant files in the public bucket because that could expose an applicant's personal information, which is why we keep these interfaces completely separate (and have a lot of double-checks along the way). 

Each of those implementations of `StorageClient` also create an inner `Client` interface, which has implementations depending on the environment the application is running in:
 - Dev client: For local servers. This client uses an emulator that mimics what the real CSP would do with files. We use those emulators for local servers so we don't need to pay for real cloud storage. Azurite is the Azure emulator and Localstack is the AWS emulator.
 - Test client: For unit tests. This client does nothing.
 - Prod client: For full deployments, including staging and production. This client connects to real CSP with real buckets.

Overall, the hierarchy is:
- `ApplicantStorageClient`: Interface for storing applicant-uploaded files
    - `AwsApplicantStorage`: Implementation for AWS
        - `LocalStackClient` (dev)
        - `NullClient` (test)
        - `AwsClient` (prod)
    - `AzureApplicantStorage`: Implementation for Azure
        - `AzuriteClient` (dev)
        - `NullClient` (test)
        - `AzureBlobClient` (prod)
- `PublicStorageClient`: Interface for storing publicly visible files like program images
    - `AwsPublicStorage`: Implementation for AWS
        - `LocalStackClient` (dev)
        - `NullClient` (test)
        - `AwsClient` (prod)
    - `AzurePublicStorage`: Implementation for Azure
        - This class is actually unimplemented right now, because program images were added while Azure support wasn't needed. It will need to be implemented to support program images in an Azure-based CE.


### `StorageUploadRequest` interface

The `StorageUploadRequest` interface should hold all the information necessary to upload a file from the browser. For security reasons, CSPs require certain information to be uploaded with the file to verify that it's a legitimate file upload -- things like an expiration date, a secret key, etc. `StorageUploadRequest` is the interface responsible for filling in that extra information.

The `StorageClient` implementations generate instances of `StorageUploadRequest` implementations (`BlobStorageUploadRequest` for Azure, `SignedS3UploadRequest` for AWS). The generated `StorageUploadRequest` is sent to the view classes so that they can render the `<form>` element and include all that extra information as `<input>` fields.

![Class diagram for StorageUploadRequest interface](https://lucid.app/publicSegments/view/ad86fe39-a028-46fb-bce8-114a738fea42/image.png)

### `FileUploadViewStrategy` interface

The controller and view classes that interact with the interfaces above might need to change the behavior of a method (for example, render a different template) depending on which storage provider is being used. To accomplish this, we make use of the [Strategy Pattern](https://en.wikipedia.org/wiki/Strategy\_pattern). We again have a generic `FileUploadViewStrategy` interface, which has different Azure and AWS implementations.

### Testing the Storage Backend

File upload functionality on your local server uses the Azurite and Localstack emulators (Azurite for Azure, Localstack for AWS). See directions in the [Routing section](https://github.com/civiform/civiform/wiki/Getting-started#setting-up-routing-for-local-testing) of the Getting started page to update your `/etc/hosts` file to make sure file upload works locally.

This is because the application makes requests to Azurite using its container name, which can only be resolved when the request is made from within the Docker network. These container names to be mapped to the loopback IP address in order for the browser to resolve requests to `azurite` to upload and get uploaded images.

Note to Googlers: if you are using your Chrome profile for your Corp account, you'll run into CORS and UberProxy errors. Switch to a personal or incognito Chrome profile.
