There are two ways to get the BIDS Toolbox running, manually or using Docker. Please, select the way that better suits your software environment.

This software uses parts of [bidskit](https://github.com/jmtyszka/bidskit).

### Manual installation

First, install the required Python dependencies: Flask, PyDicom and Numpy. These can be installed using pip as
`pip install flask flask-restful pydicom numpy`

Second, install Dcm2Niix. We recommend getting the latest version from the official repository: https://github.com/rordenlab/dcm2niix

Third, clone the repository and type the following from the parent directory: `python server.py`

### Using Docker

We provide a Dockerfile for users to build and run the BIDS Toolbox. 

Grab the Dockerfile from the Docker folder in the repository and run the following to build the container image: `docker build -t bids-toolbox <PATH-TO-DOCKERFILE>`

Then type the following to get the BIDS Toolbox running: `docker run -p 5000:5000 bids-toolbox`