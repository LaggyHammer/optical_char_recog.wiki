# Overall Solution Flow

![Solution Architecture](https://user-images.githubusercontent.com/49853088/70820545-f060dd00-1dfe-11ea-8bc8-9980f298c7da.png)

The solution approach consists of 5 major steps.
Detailed descriptions can be found on their respective pages.

## Read Files
PDF files are read from an Input folder and appended to a list.

## Image Conversion
PDF files are converted to .png image files.

## Orientation Handling
Images are checked for correct orientation and prepared for OCR.

## Text Recognition
Google's open-source Tesseract OCR Engine is used to recognize text from images and extract information related to predefined keywords. Optionally, a searchable PDF is also created.

## Excel Output
Outputs from the previous step are written to an output Excel file. Information from different images are written to different Excel sheets.