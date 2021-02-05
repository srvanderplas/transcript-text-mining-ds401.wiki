# OCRmyPDF

[Github repo](https://github.com/jbarlow83/OCRmyPDF)
[Documentation](https://ocrmypdf.readthedocs.io/en/latest/)

Sample invocation script for parallel-processing everything in a folder
```{bash, eval = F}
#!/bin/bash

# OCR everything in the original-pdfs folder and output to ocr-pdfs
# Run in project directory
cd data/original-pdfs
parallel --tag -j 4 ocrmypdf '{}' '../ocr-pdfs/{}' ::: *.pdf > data/ocr-log.log
```
