# Overview

The goal of this page is to provide guidance on standing up a JupyterHub server for Earth Engine developers who use the Python API. Potential use cases for such a server are for supporting a small research group or for teaching a workshop.

These instructions largely just refer to relevant sections of the comprehensive [Zero To JupyterHub](http://zero-to-jupyterhub.readthedocs.io/en/latest/) tutorial that is maintained by the [Jupyter](http://jupyter.org/) project team, and anyone setting up a JupyterHub should read that tutorial first. 

These instructions:
* only discuss deploying and configuring Kubernetes on Google Cloud Platform.
* utilize a customized user environment via a Docker image that includes the Earth Engine Python API and additional libraries that are useful for working with geospatial data.

# Prerequisites

* A Google account with access to Google Cloud Platform. [Signup here](https://cloud.google.com/gcp).
* A Google account with access to Earth Engine. [Signup here](https://signup.earthengine.google.com/).
* A GitHub account. [Signup here](https://github.com/join).

# Setup

## Google Cloud Platform (GCP) Setup



### Create a GCP Project

_Todo..._

### Enable Billing 

_Todo..._

### Enable the Relevant Google APIs

_Todo..._

## Create a Kubernetes Cluster

_Todo..._

## Helm

### Install Helm

_Todo..._

### Initialize Helm

_Todo..._

### Add the JupyterHub Helm chart

_Todo..._

## Add GitHub Authentication

_Todo..._

## Customizing the content served by JupyterHub

_Todo..._

# Operations

_Todo..._


# Teardown

After you are finished using your JupyterHub, you should shut down the resources so you do not incur any additional costs

## Delete the Helm Namespace

Follow these instructions: http://zero-to-jupyterhub.readthedocs.io/en/latest/turn-off.html#delete-the-helm-namespace

## Shut down the GCP Resources

Follow these instructions: http://zero-to-jupyterhub.readthedocs.io/en/latest/turn-off.html#google-cloud-platform

# References

* Zero to JupyterHub ([Docs](http://zero-to-jupyterhub.readthedocs.io), [GitHub](https://github.com/jupyterhub/zero-to-jupyterhub-k8s))
* JupyterHub ([Docs](https://jupyterhub.readthedocs.io/en/stable/), [GitHub](https://github.com/jupyterhub/jupyterhub))
* JupyterLab ([Docs](http://jupyterlab.readthedocs.io/en/stable/), [GitHub](https://github.com/jupyterlab/jupyterlab))
* Earth Engine Python API ([Docs](https://developers.google.com/earth-engine/), [GitHub](https://github.com/google/earthengine-api))
* GEE Community - Jupyter Contributions ([GitHub](https://github.com/gee-community/ee-jupyter-contrib))



