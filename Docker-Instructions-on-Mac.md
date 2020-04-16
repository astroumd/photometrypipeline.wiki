# Install dependencies

* [Install docker](https://docs.docker.com/docker-for-mac/install/)

* [Install XQuartz](https://www.xquartz.org/)

* Set XQuartz to "Allow connections from network clients"

# Run the docker container

Now we're ready to run the docker container:

`docker run -it --name photopipe -e DISPLAY=host.docker.internal:0 joedurbak/photopipe`

This will start a bash shell within the container.

Now that this is working, let's run some tests.

* Test that x-forwarding is working by running `xlogo`, and seeing if the logo appears

* Test that the pipeline is working by running, the following and replying 'y' to all of the prompts:

`
cd /work/photometrypipeline

python test.py
`

* Check the co-added output by running:

`ds9 /work/photometrypipeline/test/copy/reduced/coaddGRB190829A_20200129T021951840_r.fits`

* Check that your files are available within the container by exploring the /mnt directory


