**Setup**
* Following the lecture instructions, I pulled the [arm64 image](https://hub.docker.com/r/risserlin/bcb420-base-image) since I am on an M chip MacBook 

`docker pull risserlin/bcb420-base-image:winter2026-arm64`

* Ran the image using the following command:

```
docker run -e PASSWORD=changeit --rm \
  -v "$(pwd)":/home/rstudio/projects -p 8787:8787 \
  risserlin/bcb420-base-image:winter2026-arm64
```
* Entered **http://localhost:8787/** to the browser and login to rstudio (Note: remember to set working directory as "projects")
* Created new project and confirmed that it was available in my local directory



**Adding Additional Packages**
* First create a Dockerfile within the base directory
* Added the following information:

```
RUN R -e "BiocManager::install(c('DESeq2', 'enrichplot'))"

RUN R -e "install.packages('pheatmap')"
```



**Creating a New Container**

First, in the directory containing the newly created Dockerfile I built a new image and named it "vic_bcb420". This will contain the newly added packages.

`docker build -t vic_bcb420 .`


To run the container:
```
docker run -d \
  -p 8787:8787 \
  -e PASSWORD=coolcucumber2 \  
  -v $(pwd):/home/rstudio/projects \
  --name vic_container \
  vic_bcb420
```

To stop and remove the container:

```
docker stop vic_container
docker rm vic_container
```