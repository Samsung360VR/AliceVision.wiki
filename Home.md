This project is an extension of the official [Alicevision](https://github.com/alicevision) volumetric stitching framework. 

There is a public Docker base image built with the [Alicevision](https://github.com/alicevision)repo source code. 

`docker pull jfurton/alicevision:2020-03-10`

Note: to build jfurton/alicevision:2020-03-10, I needed a beefy computer with 64GB RAM. Also, after cloning  and checking out the [Alicevision](https://github.com/alicevision) repo, but before building the container, had to call 

`git submodule update -i`

