## 1. Prepare the files for upload

Prepare PDFs and supplementary data files as you normally would. It is highly recommended that you avoid any special characters in the file names: lowercase letters, numbers, dot, - and _ are safe.

## 2. Upload the PDF files

You will probably want to make the PDFs associated with your publication accessible. To do this, a systematically public data bucket has been prepared for this purpose.

Go to the AWS console and access the S3 application.

![image](https://user-images.githubusercontent.com/558281/215513741-2151a780-28de-4829-a59c-b8ae5d82314c.png)

In the list of buckets, locate the bucket named [opbo-bdpb--fallback-static-public](https://s3.console.aws.amazon.com/s3/buckets/opbo-bdpb--fallback-static-public?region=ca-central-1&tab=objects) and click on it.

Locate the `Upload` button.

![image](https://user-images.githubusercontent.com/558281/215514747-93a98b5a-7694-473f-834e-c0e5ebaac330.png)

In the Upload view, click on `Add files` and select all the PDFs you want to publish. Alternatively, you can also drag and drop the files directly on that page.

You could also include Excel files or any other type of files you want to make available to the world. 

![image](https://user-images.githubusercontent.com/558281/215515286-8d759755-000e-42f4-8c94-ef8363d91d02.png)

Go down to the bottom of the page and click "Upload". **Please note that the files you have uploaded are immediately public and discoverable by everyone on the web**.

## 3. Retrieve the uploaded file's public URLs

The uploaded files will be available to the general public at the following URL:

`https://opbo-bdpb--fallback-static-public.s3.ca-central-1.amazonaws.com/{filename}`

Where `{filename}` is the name of the file you have uploaded. For example, if you have uploaded a file name `test-file_en.txt`, the file will be available at the following URL: [https://opbo-bdpb--fallback-static-public.s3.ca-central-1.amazonaws.com/test-file_en.txt](https://opbo-bdpb--fallback-static-public.s3.ca-central-1.amazonaws.com/test-file_en.txt).

Always make sure the file is accessible before using it to share it with the world.

## 4. Create a JSON file for the publication

To create a new publication, you will need to create a new `.json` file containing the information relevant to the new publication. The URLs you have retrieved from the previous step will be used for the main artifact URLs.

To get started, copy and paste the following block:

```json
{
  "id": "RP-2324-000-X",
  "is_published": "2025-01-01T04:00:00.000000Z",
  "release_date": "2025-01-01T04:00:00.000000Z",
  "updated_at": "2025-01-01T04:00:00.000000Z",
  "type": "RP",
  "internal_id": "RP-2323-000-X",
  "title_en": "Lorem ipsum",
  "title_fr": "Lorem ipsum",
  "slug": "RP-2324-000-X--lorem-ipsum--lorem-ipsum",
  "artifacts": {
    "main": {
      "en": {
        "public": "https://opbo-bdpb--fallback-static-public.s3.ca-central-1.amazonaws.com/test-file_en.txt"
      },
      "fr": {
        "public": "https://opbo-bdpb--fallback-static-public.s3.ca-central-1.amazonaws.com/test-file_fr.txt"
      }
    }
  },
  "metadata": {
    "abstract_en": "Lorem ipsum, this is my description.",
    "abstract_fr": "Lorem ipsum, ceci est ma description.",
  },
}
```

It is strongly recommended to open the `.json` file of an existing publication to better understand the row of each field. For example, open a [costing note](https://opbo-bdpb--fallback-source.s3.ca-central-1.amazonaws.com/Publications/LEG-2021-028-S.json) that has a fairly simple structure. Note that publication payloads that were generated automatically will contain many more fields that the example above. The fallback site generator doesn't use these fields and you can therefore avoid filling them in.

Go to the page dedicated to editing JSON files of existing publications in this wiki to learn how to edit this file.

## 5. Upload the `json` file to the source bucket

Follow the same procedure as #2 to upload the publication `.json` file, but use the following bucket and destination instead:

Bucket: [opbo-bdpb--fallback-source](https://s3.console.aws.amazon.com/s3/buckets/opbo-bdpb--fallback-source?region=ca-central-1)

Destination: `Publications` folder.

## 6. Regenerate fallback site.

Use the procedure #1 outlined in DCI-BCPP-02 action sheet to regenerate the fallback site.