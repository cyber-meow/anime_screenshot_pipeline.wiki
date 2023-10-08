**Arrange folder in n_characters/character format**

- This takes 30 secs to 1 min per 1K images on my laptop.
- If you start from this stage, please set `--src_dir` to the training folder to arrange (`/path/to/dataset_dir/training/{image_type}` by default).
- In-place operation.

Effect of `--max_character_number` and `--min_images_per_combination` are readily mentioned in [Dataset Organization](https://github.com/cyber-meow/anime_screenshot_pipeline/wiki/Dataset-Organization). You can also set `--arrange_format character` to remove the level that specifies the number of characters.