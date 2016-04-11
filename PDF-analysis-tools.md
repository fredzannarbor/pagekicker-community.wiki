PageKicker includes several tools for extended analysis of PDF documents and collections of documents.

## montageur.sh

**montageur** is a preliminary effort at creating a visual "gist" of a PDF document.  The program extracts all the images from a PDF, discards very small ones under a 1000-byte-size threshold (these are usually typographic elements such as bullets and dingbats), then a) creates a poster-size montage of all images and b) a smaller graphic containing the top "n" images by descending image size, which is a crude proxy for relevance.  

Requires: pdfimages, fdupes, pdftk, imagemagick

Syntax:

montageur.sh --pdfinfile --maximages --outfile --montageurdir --tmpdir --environment --tmpdir --passuuid

pdfinfile must be supplied explicitly, all others have reasonable defaults

outputs:
* all unique jpegs from PDF plus a zip of same are found in montageurdir
* montage.jpg 
* montagetopn.jpg




