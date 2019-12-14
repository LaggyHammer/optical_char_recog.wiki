### Reading Files
The `read_file_names` function uses python's inbuilt functionality `os.listdir()` to get names of all the files present inside a folder which is given as an argument to the function. These names are then altered to include their full relative address and appended to a list called `filename_list`.

### Converting PDFs to Images
The Tesseract OCR engine does not take PDF files as input. Therefore the `pdf_to_image` function is used to convert the list of files received from the `read_file_names` function to a dictionary containing filenames as keys and the image objects as values. The PyPI package `pdf2image` is used for this purpose. These image objects are not stored permanently as .png files. The dictionary is returned as the function output.