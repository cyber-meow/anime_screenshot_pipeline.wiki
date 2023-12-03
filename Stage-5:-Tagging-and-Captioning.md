**Tag, prune tags, and caption**

- This takes 1~2 mins per 1k images on my laptop.
- If you start from this stage, please set `--src_dir` to the training folder with images to tag and caption (can be independently used as tagger).
- In-place operation.
- After this stage, you can edit tags and characters yourself using suitable tools, especially if you put `--save_aux processed_tags characters`. More details follow.

### Tagging

In this phase, we use a publicly available taggers to tag images.

- `tagging_method`: Choose a tagger available in [waifuc](https://github.com/deepghs/waifuc).  
    Choices: deepdanbooru, wd14_vit, wd14_convnext, wd14_convnextv2, wd14_swinv2, mldanbooru.  
    Default is wd14_convnextv2.
- `overwrite_tags`: Overwrite existing tags even if tags exist in metadata.
- `tag_threshold`: Threshold for tagger.


### Tag pruning

For now tag pruning goes through 3 steps. You can deactivate tag pruning by setting `--prune_mode none`.

- Prune blacklisted tags. Remove tags in the file `--blacklist_tags_file` (one tag per line). Use [blacklist_tags.txt](https://github.com/cyber-meow/anime_screenshot_pipeline/blob/main/configs/tag_filtering/blacklist_tags.txt) by default.
- Prune overlap tags. This includes tags that are sub-string of other tags, and overlapped tags specified in `--overlap_tags_file`. Use [overlap_tags.json](https://github.com/cyber-meow/anime_screenshot_pipeline/blob/main/configs/tag_filtering/overlap_tags.json) by default.
- By default `prune_mode` is set to `character`. In this case, if an image contains character, we try to remove hair, eye, and skin related tags using hard defined rules. Set `--prune_mode minimal` to skip this step.

All the tags are saved to the field `processed_tags` of metadata. We also process by this field if it exists by default (unless `--overwrite_tags` is used). If you want to process from the field `tags`, you should use `--process_from_original_tags`. 

### Tag ordering

I consistently put 'solo', '1girl', '1boy', 'Xgilrs', 'Xboys' at the beginning. After that, `sort_mode` can be one of the following
- `original`: use original order
- `shuffle`: random shuffling
- `score`: only applicable when tagger is used. Tagger produces score. We then put tags with higher score in front.

After sorting at most `--max_tag_number` tags are kept.

### Captioning

This step uses tags and other fields to produce captions, saved in `caption` field of metadata.

- `separator`: Tags are always separated by commas. This is used to separate characters and information from different fields.
- `use_XXX_prob`: The probability of using some sort of information. Use `--help` to see all. Some of them have no effect for the moment.
- `caption_no_underscore`: Remove all underscores from captions (note that underscores are always removed from tags---except for '\^\_\^').

### Manual inspection: Tag and character editing

You can use `--save_aux` to save some metadata fields to separate files and use `--load aux` to load them.

Typically, you can run with `--save_aux processed_tags characters`. You then get files with names like `XXX.processed_tags` and `XXX.characters`. These can be batch edited with tools such as [dataset-tag-editor](https://github.com/toshiaki1729/stable-diffusion-webui-dataset-tag-editor) or [BatchPrompter](https://github.com/Snowad14/BatchPrompter). These changes can then be loaded with `--load_aux processed_tags characters`. Remember to run again from this stage to update captions.

- Since tags are not overwritten by default, you don't need to worry about tagger overwriting the edited tags.
- It is better to correct detected characters after stage 3. Here you can edit `XXX.characters` to add non-detected characters (like viewed from behind).
- :warning: If you edit caption directly, running this stage again will overwrite the changes.