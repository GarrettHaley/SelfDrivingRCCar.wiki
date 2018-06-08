# Machine Learning Club Docker Set Up
## Whats included
1. Ubuntu 16.04 LTS
1. Python 3.5.2
1. Tensorflow 1.6.0
1. Keras 2.1.5
1. PyTorch 0.3.1
1. OpenCV 3.4.1
1. Jupyter Notebook
1. Numpy, Scipy, Scikit Learn, Scikit Image, Pandas, Matplotlib, Pillow
1. Caffe
1. Java JDK
1. PyCocoTools (MS COCO dev kit)
## Install Docker
https://docs.docker.com/install/
## Running the Docker Image
docker run -it -p 8888:8888 -p 6006:6006 -v ~/:/host waleedka/modern-deep-learning
## Running Jupyter Notebook
cd /host
jupyter notebook --allow-root
## Alternatively, combine the previous two steps and start Jupyter Notebook without logging into the container:
docker run -it -p 8888:8888 -p 6006:6006 -v ~/:/host waleedka/modern-deep-learning jupyter\ notebook --allow-root /host
