This is the main approach to importing images or files.

1. Make sure all the files you wish to import are present in your site's public files directory.
2. Make sure your content has a file or image field. E.g. "Image" field on a content type that saves to the public files.
3. Create a feed import. E.g. a csv of nodes
4. In the import mapping select "image:uri" and map it to your source "uri".
5. In the csv make sure the "uri" column contains the filename prepended with "public://". If any of the images are in subdirectories under "files", then they will be like this example: "public://myimagedirectory/myfile.jpg".
6. Preview and then run the import.