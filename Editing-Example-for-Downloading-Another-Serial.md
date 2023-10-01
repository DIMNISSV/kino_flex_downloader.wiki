This guide will walk you through the process of editing the provided Python script to download episodes of another serial. Follow the steps below to adapt the script for your desired serial.

### Step 1: Choose Your Serial

Firstly, decide which serial you want to download. Replace `'disenchantment'` with the slug of your chosen serial in the following lines:

```python
get_all_links('your_serial_slug', '')
gen_bats('your_serial_slug')
```

### Step 2: Set Paths

Update the paths where the script will download and store files. Modify the `raws_pth` and `out_pth` variables with the appropriate directories for your system:

```python
raws_pth = Path(r'your\raws\directory')
out_pth = Path(r'your\output\directory')
```

### Step 3: Run the Script

Run the modified script. It will fetch the links for your chosen serial, generate batch files, and download the episodes accordingly.

### Step 4: Optional Customizations

Feel free to customize the download and conversion settings based on your preferences. You can adjust the parameters in the `download_args` and `ff_io_args` functions as needed.

```python
# Example modification in download_args
def download_args(i: str) -> tuple:
    fu = FlexUrl(i)
    pth = raws_pth / fu.season
    pth.mkdir(parents=True, exist_ok=True)
    return fu.url, pth / fu.episode[1:]
```

### Step 5: Execute Batch Files

After running the script, you'll find batch files in the specified `raws_pth` directory. Execute these batch files sequentially (1. download_audio.bat, 2. download_video.bat, 3. concatenate.bat, 4. convert.bat) to download, process, and convert the episodes.

Now you have successfully adapted the script to download episodes of your chosen serial. Enjoy watching!