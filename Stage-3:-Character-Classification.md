**0-shot character clustering or few-shot character classification without training**

- This takes ~5 mins for 3k images on my laptop (from 4 episodes).
- If you start from this stage, please set `--src_dir` to the folder containing images to classify (like the `.../cropped` folder from the second stage or the `.../classified` folder from this stage).
- Output folder:  `/path/to/dataset_dir/intermediate/{image_type}/classified`
- **Recommended:** After this stage, you can go over the images to rename clusters, construct`--character_ref_dir` and rerun from this stage, and move character images around for correction. More details follow.

### Detailed instructions

The working horse of this new pipeline is the [ccip embedding](https://deepghs.github.io/imgutils/main/api_doc/metrics/ccip.html). It allows to perform 0-shot character clustering!

Nonetheless, even if the model knows how to cluster characters it does not know the names of characters. Moreover, a character can be split into multiple clusters in an undesired way and some character may just contain random people from the anime. There are two ways to fix this.
- Provide `--character_ref_dir` as explained in README to perform few-shot classification.
- Go through the sub-folders of `.../classified`, merge, and rename them accordingly. All the non-relevant characters should go into `-1_noise` folder.

A recommendation is to first run without any reference folder. Use the obtained sub-folders to construct reference folder and run this stage again. Finally, you can go through all the resulting sub-folders your self to check the content and move characters to the correct folder or remove images with no characters.

### Remarks

- ccip embeddings are cached, so you will not compute them again if you start from `.../classified`.
- You only need to move the images during manual inspection. In the next stage the program will find the corresponding metadata and cached file themselves. (For the moment you will not be able resume from this stage without corresponding metadata in the same folder though.)
- The character name would be a random string if you run without `--character_ref_folder`. This will be ok for pivotal tuning methods where we associate text embeddings to characters as we can rename embeddings afterwards.
- :warning: Avoid putting comma in character names if you use `--load_aux characters` later as character names are separated by commas and a character name with commas will then be recognized as multiple characters

### Technical details

TODO
