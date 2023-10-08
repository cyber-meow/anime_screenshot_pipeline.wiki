## Stage 4: Image Selection and Resizing

**Resize images with characters to training folder with resizing**

- This takes ~1 min per 1k images on my laptop.
- If you start from this stage, please set `--src_dir` to the folder containing both `classified` and `raw` (`/path/to/dataset_dir/intermediate/{image_type}` by default).
- Output folder:  `/path/to/dataset_dir/tranining/{image_type}`
- After this stage, you can go over the images to select those you want to keep.

The images obtained after this stage are meant to be the ones used for training.

### Image selection criteria

The folder names from `.../classified` directory are first read and save in the `characters` field of the images' metadata (cropped and original alike). Folder names here are of the form `{number}_{chracter_name}` by default but using simply `{character_name}` is also acceptable as long as it does not start with `{number}_` (otherwise the program parse with the first format). After this, the images are selected in the following way:

- For cropped images: select those with size smaller than half of the original image
- For original images:
    - Selected those with characters
    - Selected `--n_anime_reg` images with no characters for style regularization (use all if there are not enough no character images)

:warning: The cropped images are mapped back to the original images using file paths. Thus, moving the original images to another place, removing them, or renaming them would cause errors at this stage.

### Command line arguments

- `overwrite_trigger_word_info`: The file `trigger_words.csv` is also saved at this stage. By default the original content of the file is kept if it exists. With this argument the file is completely overwritten.
- `no_resize`: Copy file instead of resize.
- `filter_again`: Go through the dataset and remove similar images again as in the first stage (cropped images can be similar even the full image is not).
- `max_size`: Max image size to resize to (the shorter edge is aligned). Default is 768.
- `image_save_ext`: Image extension for resized image. Default is `.webp`.
- `n_anime_reg`: Number of images with no characters to put in the dataset (can be background, random people, etc.).