### Build using Docker

```sh
docker build -t latex .
docker run --rm -i -v "$PWD":/data latex pdflatex cv.tex
docker run --rm -i -v "$PWD":/data latex pdflatex xyz.tex
```
