**Extract 5000~10000 frames per episode of 24 minutes and remove similar images**

- This stage take 5~10 minutes per episode on my laptop.
- `--src_dir` should be a folder containing the videos to process.
- Output folder: `/path/to/dataset_dir/intermediate/{image_type}/raw`
- After this stage, you can go over the images to select those you want to keep.

### Frame extraction

**Requirements: `ffmpeg` with [mpdecimate](http://underpop.online.fr/f/ffmpeg/help/mpdecimate.htm.gz) filter; cuda support is optional but highly recommended**

For the moment being, I directly rely on calling `ffmpeg` command like

```
file_pattern="${dst_ep_dir}/${prefix}EP$((ep_init+i))_%d.png"

ffmpeg -hwaccel cuda -i $filename -filter:v \
"mpdecimate=hi=64*200:lo=64*50:frac=0.33,setpts=N/FRAME_RATE/TB" \
-qscale:v 1 -qmin 1 -c:a copy "$file_pattern"
```

**:warning: It is important to ensure that every image has different name at this stage. Otherwise some images will be overwritten later.**

- `extract_key`: Extract key frames instead of using mpdecimate filter.
- `image_prefix`: This allows you to give a prefix to the extracted images.
- `ep_init`: When you split the process in multiple runs. You should either set different `--image_prefix` or adjust `--ep_init` to specify which episode you start from. Note that the processing order is obtained by sorting the filenames, and thus the episode given here could be different from the actual one if the filename does not have a consistent format.


The use of [mpdecimate](http://underpop.online.fr/f/ffmpeg/help/mpdecimate.htm.gz) filter removes consecutive frames that are too similar. Enabling the filter makes a big difference in both processing speed and the number of extracted frames (probably 10 times fewer images with the filter). For now I have not found a python-only way to achieve the same.  
An even more aggressive approach would be to keep only the key frames (I may add the option later).

### Similar Image Removal

This step uses `fiftyone` and mobilenet to remove similar images, reduces dataset size by a factor of 2 to 10 depending on the anime.

Since the extracted images can take a lot of place, I have made the decision to combine the two steps and perform removal for each episode independently after its frames are extracted. I also do a final pass on all the extracted images at the end to remove repeated images in notably OP and ED.

- `no_remove_similar`: Put this argument to skip this step.
- `similar_thresh`: The threshold above which we judge that two images are too similar. Default is 0.985.
- `detect_duplicate_model`: You can use other model than the default mobilenet. Check `fiftyone` documentation to see what models are available.

:warning: If you are also using Ubuntu 22.04 you may encounter problem importing `fiftyone` once it gets installed. Please check [this thread](https://github.com/voxel51/fiftyone/issues/1803) for some troubleshooting.
