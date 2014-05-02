# Performing Basic Tasks

## Getting Images out of the Main Gallery
`ImgurGalleryImageList list = await ImgurApiSource.Instance.GetMainGalleryImagesAsync(_sectionType, MainGallerySort.viral, currentPage);`

You can retrieve the list of images by hitting `list.Images` in this example.  It will return an `IEnumberable `with the images in tow.

## Fetching Image Details
`ImgurImage imageFilledInWithDetails = await ImgurApiSource.Instance.GetImageDetailsAsync(i.ID);`

## Uploading an Image From a File
Slightly harder, but still easy:
```
        public async Task<Boolean> UploadObjectAsync()
        {
            IBuffer filebuffer = await Windows.Storage.FileIO.ReadBufferAsync(FileBackingForPhoto);
            DataReader reader = DataReader.FromBuffer(filebuffer);
            Byte[] imageBytes = new Byte[filebuffer.Length];

            reader.ReadBytes(imageBytes);

            _uploadedImage = await ImgurApiSource.Instance.PostImageAnonymousAsync(imageBytes,
                                                                  ImageTitle == null ? String.Empty : ImageTitle,
                                                                  ImageDescription == null ? String.Empty : ImageDescription);

            // Update the properties that we don't get back from the returned image
            _uploadedImage.Title = ImageTitle == null ? null : ImageTitle;
            _uploadedImage.Description = ImageDescription == null ? null : ImageDescription;

        }
```

## Posting an Image by URL
`ImgurImage test = ImgurApiSource.Instance.PostImageAnonymousAsync(TestImage, "Hello", "DescriptionTest")`