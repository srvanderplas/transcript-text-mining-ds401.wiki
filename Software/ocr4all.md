# OCR4All

[Github page](https://github.com/OCR4all)
[Getting started guide](https://github.com/OCR4all/getting_started)
- [Docker setup guide](https://github.com/OCR4all/getting_started/blob/master/ocr4all-setup_guide_docker.pdf)
- [OCR4ALL docker image setup](https://github.com/OCR4all/docker_image)
- Start the container with:    
```
docker run \
    -p 8085:8080 \
    -u `id -u root`:`id -g $USER` \
    --name ocr4all \
    -v /home/susan/Projects/CSAFE/2020-legal-transcript-text-mining/data/ocr4all:/var/ocr4all/data \
    -v /home/susan/Projects/CSAFE/2020-legal-transcript-text-mining/data/ocr4all-models:/var/ocr4all/models/custom \
    -it ls6uniwue/ocr4all
```
(this obviously depends on your folder structure...)
