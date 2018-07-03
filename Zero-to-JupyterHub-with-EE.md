# Overview

The goal of this page is to provide guidance on standing up a JupyterHub server for Earth Engine developers who use the Python API. Potential use cases for such a server are for supporting a small research group or for teaching a workshop.

These instructions largely just refer to relevant sections of the comprehensive [Zero To JupyterHub](http://zero-to-jupyterhub.readthedocs.io/en/latest/) tutorial that is maintained by the [Jupyter](http://jupyter.org/) project team, and anyone setting up a JupyterHub should read that tutorial first. 

These instructions:
* only discuss deploying and configuring Kubernetes on Google Cloud Platform.
* utilize a customized user environment via a Docker image that includes the Earth Engine Python API and additional libraries that are useful for working with geospatial data.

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





