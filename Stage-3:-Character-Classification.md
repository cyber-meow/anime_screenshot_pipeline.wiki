**0-shot character clustering or few-shot character classification without training**

- If you start from this stage, please set `--src_dir` to the folder containing images to classify (like the `.../cropped` folder from the second stage or the `.../classified` folder from this stage).
- Output folder:  `/path/to/dataset_dir/intermediate/{image_type}/classified`
- **Recommended:** After this stage, you can go over the images to rename clusters, construct / modify `--character_ref_dir` and rerun from this stage, and move character images around for correction. More details follow.

## Overview

The working horse of this new pipeline is the [ccip embedding](https://deepghs.github.io/imgutils/main/api_doc/metrics/ccip.html). It allows to perform 0-shot character clustering!

Nonetheless, even if the model knows how to cluster characters, it does not know the names of characters. Moreover, a character can be split into multiple clusters in an undesired way and random people could be wrongly attributed to a certain character class. To overcome this, we rely on both "existing character metadata" and a "character reference directory". Overall, the classification process goes over the following steps:

1. Extract or load CCIP features from the source directory.
2. Perform OPTICS clustering to identify clusters of images.
3. (Optional) Determine labels for images that do not belong to any clusters.
4. Merge clusters based on similarity. This involves:
    - **Mapping clusters to characters using reference images (if provided):** It first utilizes any provided reference images to map clusters directly to specific characters.
    - **Using image metadata to determine character labels for clusters (if available):** If no reference images are provided or after the first step is completed, the process uses available image metadata to assign labels to clusters.
    - **Merging remaining clusters based on similarity:** In the absence of the previous two steps, or when `--keep_unnamed_clusters` is set, any remaining clusters that haven't been labeled through the first two methods are merged based on their similarity. This step ensures that similar characters or images are grouped together even in the absence of reference images or metadata.
5. (Optional) Apply a final filtering step to ensure character consistency.


## The use of reference directory

Please refer to [Organization of the Character Reference Directory
](https://github.com/cyber-meow/anime_screenshot_pipeline/wiki/Organization-of-the-Character-Reference-Directory) for instructions on how the reference directory should be organized.

- `character_ref_dir`: Directory containing reference character images.  
  **Example usage:** `--character_ref_dir /path/to/character_ref_dir`
- `n_add_to_ref_per_character`: Number of additional reference images to add to each character from classification result. Default is 0.  
  **Example usage:** `--n_add_to_ref_per_character 20`

## The use of metadata in booru pipeline

Existing character metadata are only taken into account for the `booru` pipeline. In this case, character metadata are not only utilized to determine the labels for clusters, but also to ensure that character assignment is consistently aligned with these metadata. It is important to note that even with this reliance on metadata, the process of character assignment is still essential for the following two reasons:

1. **Ambiguity in Cropped Images:** We are not able to identify the characters of each cropped image based solely on booru metadata when the original image contains multiple characters. 
2. **Enhanced Classification through References:** The use of reference-based classification at this stage allows for a more nuanced and detailed classification. This method can distinguish between different appearances, outfits, and other variations of a character, aspects that are often not detailed in booru metadata.

There are two arguments that are specific to the use of metadata here.

- `ignore_character_metadata`: Ignore existing character metadata during classification (only relevant for `booru` pipeline as metadata are always ignored in `screenshots` pipeline).  
  **Example usage:** `--ignore_character_metadata`
- `accept_multiple_candidates`: Force label attribution even when multiple candidates are available. This typically happens to a character that always appear with another specific character, or some  form of a character that is recognized as a character tag in booru.   
  **Example usage:** `--accept_multiple_candidates`

### Clustering

The initial clustering phase ensures that we include only people who appear with sufficient frequency. The cluster merging phase ensures that we do not end up with too many clusters at the end.

- `cluster_min_samples`: Minimum cluster samples in character clustering. Default is 5.  
  **Example usage:** `--cluster_min_samples 10`
- `cluster_merge_threshold`: Cluster merge threshold in character clustering. Default is 0.85.  
  **Example usage:** `--cluster_merge_threshold 0.75`
- `keep_unnamed_clusters`: Keep unnamed clusters when reference images are provided or when characters are available in metadata. Otherwise all images from these clusters are viewed as "noise".   
  **Example usage:** `--keep_unnamed_clusters`

## Extract from noise and final filtering

In steps 3 and 5 mentioned in the overview, we may perform extraction to assign unclustered images to existing clusters or labeled classes. Additionally, a final filtering step could be conducted at step 5 to exclude images that significantly differ from others in their respective classes.

- `no_extract_from_noise`: Disable matching character labels for noise images.  
  **Example usage:** `--no_extract_from_noise`
- `no_filter_characters`: Disable final filtering for character consistency.  
  **Example usage:** `--no_filter_characters`
- `same_threshold_rel`: Relative threshold for determining whether images belong to the same cluster for noise extraction and filtering. Default is 0.6.  
  **Example usage:** `--same_threshold_rel 0.5`
- `same_threshold_abs`: Absolute threshold for determining whether images belong to the same cluster for noise extraction and filtering. Default is 20.  
  **Example usage:** `--same_threshold_abs 30`

Note that for filtering and noise extraction, it is sufficient to for the number or proportion of "similar" images to be larger than the lower of these two thresholds.


## Suggested workflow

As booru images come with metadata information, you may set `--n_add_to_ref_per_character` to a positive number for booru images. In the case of parallel processing, this also ensures that reference-based classification for `screenshots` pipeline only get performed after these reference images are added. Moreover, with `--keep_unnamed_clusters` set and `--end_stage` set to 3, you can further go through the classified sub-folders to refine the reference directory and run this stage again. Finally, you can go through all the resulting sub-folders yourself to check the content and move characters to the correct folder or remove images with no characters, before launching the remaining of the process.

## Remarks

- ccip embeddings are cached.
- You only need to move the images during manual inspection. The script finds the corresponding metadata and cached file themselves as long as they are still under `classified`.
- The character name would be a random string if you run without `--character_ref_folder`. This will be ok for pivotal tuning methods where we associate text embeddings to characters as we can rename embeddings afterwards.
- :warning: Avoid putting comma in character names if you use `--load_aux characters` later as character names are separated by commas and a character name with commas will then be recognized as multiple characters