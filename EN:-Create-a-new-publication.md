## 1. Create a JSON file for the publication

To create a new publication, you will need to start by creating a new `.json` file containing the information relevant to the new publication.

It is strongly recommended to use the `.json` file of an existing publication as a starting point. For example, use a [costing note](https://opbo-bdpb--fallback-source.s3.ca-central-1.amazonaws.com/Publications/LEG-2021-028-S.json) that has a fairly simple structure.

Then go to the page dedicated to editing JSON files of existing publications in this wiki to learn how to edit this file.

## 2. Prepare the files

Prepare PDFs and supplementary data files as you normally would. It is highly recommended that you avoid any special characters in the file names: lowercase letters, numbers, dot, - and _ are safe.

## 3. Upload the PDF files

You will probably want to make the PDFs associated with your publication accessible. To do this, a systematically public data bucket has been prepared for this purpose.

Go to the AWS console and access the S3 application.

![image](https://user-images.githubusercontent.com/558281/215513741-2151a780-28de-4829-a59c-b8ae5d82314c.png)

In the list of buckets, locate the bucket named `opbo-bdpb--fallback-static-public` and click on it.

Locate the `Upload` button.

![image](https://user-images.githubusercontent.com/558281/215514747-93a98b5a-7694-473f-834e-c0e5ebaac330.png)

In the Upload view, click on `Add files` and select all the PDFs you want to publish. Alternatively, you can also drag and drop the files directly on that page.

You could also include Excel files or any other type of files you want to make available to the world. 

![image](https://user-images.githubusercontent.com/558281/215515286-8d759755-000e-42f4-8c94-ef8363d91d02.png)

Go down to the bottom of the page and click "Upload". **Please note that the files you have uploaded are immediately public and discoverable by everyone on the web**.

## 4. Retrieve the uploaded file's public URLs

The uploaded files will be available to the general public at the following URL:

`https://opbo-bdpb--fallback-static-public.s3.ca-central-1.amazonaws.com/{filename}`

Where `{filename}` is the name of the file you have uploaded. For example, if you have uploaded a file name `test-file_en.txt`, the file will be available at the following URL: [https://opbo-bdpb--fallback-static-public.s3.ca-central-1.amazonaws.com/test-file_en.txt](https://opbo-bdpb--fallback-static-public.s3.ca-central-1.amazonaws.com/test-file_en.txt).

Always make sure the file is accessible before using it to share it with the world.