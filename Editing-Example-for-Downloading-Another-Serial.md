This guide will show you how to modify the provided Python script for downloading episodes of another series and how to change the download commands. Follow the steps below to adapt the script for your series and switch the commands to use `ffmpeg` for downloading.

### Choose Your Series

Firstly, decide which series (or movie) you want to download.

Go to [kino-flex.ru](https://kino-flex.ru), select the desired series, and copy its slug from the URL. For example, for the link `https://kino-flex.ru/serial/shameless`, the slug would be `shameless`.

Replace `'disenchantment'` with the slug of your chosen series in the following lines:

```python
get_all_links('your_series_slug', '')
gen_bats('your_series_slug')
```

### Set Paths

Update the paths where the script will download and store files. Modify the `raws_pth` and `out_pth` variables with the appropriate directories for your system:

```python
raws_pth = Path(r'your\directory\raws')
out_pth = Path(r'your\directory\output')
```

If all the formats in which you download are different from the output files, you can save everything in one place. You can replace these two lines with one like this:

```python
raws_pth = out_pth = Path(r'your\common\directory\')
```

### Change Download Commands

If, for example, you don't have `yt-dlp`, you can slightly modify the code in `gen_bats` to use `ffmpeg`.

```python
# Example modification in gen_bats for using ffmpeg
def gen_bats(slug: str):
    # ...
    # Generating bat for downloading videos using ffmpeg
    batgen.generate(links, 'ffmpeg -i %s -c copy "%s.mp4"',
                    download_args, raws_pth / '2. download_video.bat')
    # ... other commands remain unchanged ...
```

Now you have successfully adapted the script for downloading episodes of your chosen series and changed the commands to use `ffmpeg`. Enjoy your watching!