**Crop independent characters into a separate folder**

- This stage take 5~10 minutes per episode on my laptop.
- If you start from this stage, please set `--src_dir` to the folder containing all the images to process (like the `.../raw` folder from the first stage).
- Output folder:  `/path/to/dataset_dir/intermediate/{image_type}/cropped`
- After this stage, you can go over the images to select those you want to keep.

### Command line arguments

- `min_crop_size`: Minimum size for cropped image (shorter edge). Smaller images are dropped. Default is 320.
- `remove_no_head`: Do not save images without head during cropping.
- `remove_no_face`: Do not save images without face during cropping (this can be problematic if you want to learn how to draw characters from behind).