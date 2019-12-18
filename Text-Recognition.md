Text recognition is done entirely within the `image_ocr` function which takes a dictionary of file names and images as input along with parameters to determine whether to output searchable PDFs and text files or not.

## OCR Engine

The program uses Google's open source [Tesseract OCR Engine](https://opensource.google/projects/tesseract) to recognize text on the engineering drawings.

The correctly oriented images are passed through the engine which outputs the recognized text in string form. The engine tries to read the image as consisting of a text paragraph.

## Optional Outputs

Optionally, the function also writes recognized text to a `.txt` file and outputs a searchable PDF file for the image as well.

## Function Output(s)

Thereafter, several separate functions are executed to find keywords inside the text. The outputs from these functions are added to a dictionary that is then returned by the function.
