# Illustrator Text Line Combiner

An Adobe Illustrator ExtendScript utility that reconstructs words from documents where text has been broken into individual letter-sized text frames.

The script groups editable text frames by horizontal position, sorts letters from left to right, detects larger gaps as word breaks, and creates replacement text frames containing the reconstructed words.

## Features

- Groups text frames into horizontal rows using a vertical-position tolerance.
- Sorts characters by their horizontal position.
- Detects gaps between characters to identify word boundaries.
- Recreates each word as an editable Illustrator text frame.
- Carries over the font and size from the first character in each reconstructed word.
- Removes the original character frames after reconstruction.

## Requirements

- Adobe Illustrator with scripting enabled.
- A document containing editable text frames.
- Unlocked/visible document layers; the script attempts to unlock and show layers before processing.

## Run the script

1. Open the Illustrator document.
2. Save a backup before running the script.
3. Choose **File → Scripts → Other Script...**
4. Select `combine-text-lines.jsx`.

The script processes the document's text frames and displays a completion message when it finishes.

## How it works

1. Collects editable text frames in the active document.
2. Groups frames into rows based on their vertical positions.
3. Sorts each row from left to right.
4. Starts a new word when the gap between adjacent frames reaches the configured threshold.
5. Creates a new text frame for each reconstructed word.
6. Removes the original character frames.

## Important

Run this on a duplicate of your document first. The script removes the source text frames after creating the reconstructed words. Its spacing threshold and row tolerance are fixed in the script and may need adjustment for different documents, fonts, or layouts.

## License

MIT License © Chris Kirby
