# Python ASCII Image Generator

A small Python script that converts an image into:

- An ASCII-art text file (`Output.txt`)
- A colored PNG preview (`output.png`)

The script resizes the source image, maps grayscale brightness to characters, and renders the resulting characters using the included `lucon.ttf` font.

## Requirements

- Python 3
- Pillow

Install Pillow with:

```bash
pip install Pillow
```

## Usage

1. Place the image you want to convert in the same directory as `asciiGen.py`.
2. Run the script:

   ```bash
   python asciiGen.py
   ```

3. Enter the image filename when prompted. For example:

   ```text
   Enter the image you want to convert(same dir): simon.jpeg
   ```

## Output

- `Output.txt` contains the ASCII-art representation.
- `output.png` contains a rendered, colored version of the ASCII art.

## Example Files

The project includes example assets:

- `simon.jpeg` - sample input image
- `lucon.ttf` - font used for the PNG output
- `Output.txt` - generated ASCII text
- `output.png` - generated PNG preview

## How It Works

1. The input image is opened and resized using a scale factor of `0.09`.
2. The resized pixels are converted to grayscale.
3. Each grayscale value is mapped to a character from a brightness-based character list.
4. Characters are written to `Output.txt` and drawn to `output.png`.
