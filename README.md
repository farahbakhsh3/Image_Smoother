# Image Smoother

A small Python image-processing project demonstrating neighborhood-based filtering with explicit pixel loops and NumPy arrays.

## Included scripts

### main.py — local mean smoothing

- Reads 01.jpg from the current working directory.
- For each pixel and color channel, averages the in-bounds pixels in a 3x3 neighborhood.
- Edge pixels use fewer samples because out-of-image neighbors are ignored.
- Displays the original and smoothed images in a Matplotlib window.

### Conv2D.py — kernel-based filtering

- Reads the same 01.jpg input.
- Applies the 3x3 kernel defined in the script to each color channel.
- Treats out-of-image neighbors as zero-valued pixels.
- Displays the original and filtered images.

Both scripts use nested Python loops for clarity rather than performance.

## Requirements

Install dependencies with:

    python -m pip install numpy matplotlib scikit-image tqdm

## Run

Place an image named 01.jpg in the repository root and run either script from that directory:

    python main.py
    python Conv2D.py

Each script opens a Matplotlib window. Close the window to finish.

## Input and output behavior

- The input path, kernel, and output location are currently fixed in source code.
- The scripts allocate an output array with the input image dimensions.
- Results are displayed in memory; processed images are not saved to disk.
- Border handling differs: main.py averages only valid neighbors, while Conv2D.py uses zero padding.

## Limitations

- These educational implementations are not optimized for large images. Vectorized filters or established image-processing libraries will be faster.
- Conv2D.py currently uses a kernel whose coefficient sum is zero. Its zero-sum branch clips the raw response instead of normalizing it as a blur kernel; this script should be understood as a kernel-filtering demonstration, not an equivalent mean blur.
- No automated test suite is currently included.

## License

GNU General Public License v3.0. See LICENSE.
