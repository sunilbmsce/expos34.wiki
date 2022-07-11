Please follow the below instructions for installing Financial Report tool. 

Please check your access to AWS and Snowflake. If need to get access please refer to [Pre-install-access-and-configuration](https://github.com/sunilbmsce/expos34/wiki/Pre-install-access-and-configuration)

### Step 1. Log into AWS management console using the [AWS URL](dummy url).

A successful login should look like below. 

<img src="https://user-images.githubusercontent.com/9046487/177590443-4ac37223-5caa-4745-acfa-b8bdd074dc1d.png" width="400" height="400" >

If you don't have access to AWS please refer to [AWS Access](https://github.com/sunilbmsce/expos34/wiki/Pre-install-access-and-configuration/#step-2-apply-for-access-to-aws) on how to request access. 

### Step 2. Launch Elastic Compute (EC2) instance 

Please follow the below set of instruction to launch an EC2 instance

> Search for EC2 as shown in the image and click on the blue EC2 link

<img src="https://user-images.githubusercontent.com/9046487/178370285-9409b1f0-7e9c-4d80-891a-3eb77a4a55e7.png" width="400" height="400" >

> Click on launch instance 

<img src="https://user-images.githubusercontent.com/9046487/178370302-7d5c6300-762d-4b82-99c1-0c5e83310f0d.png" width="400" height="400" >

> **If successful, you should see this screen:**

<img src="https://user-images.githubusercontent.com/9046487/178370368-2fd3d8bf-b813-4f44-9be4-2abc9c62ed62.png" width="400" height="400" >

### Step 3. Setup environment variables 
> Run the below command to setup environment variables 

```ssh -i ~/.ssh/jupyterhub.pem centos@ec2-35-183-116-177.ca-east-1.compute.amazonaws.com```

### Step 4. Run command to install
> Run the below command to install the Financial Reporting application 

```pip intall finreport```

### Step 5. Install validation
> Run the below command to validate a proper install

```run finreport```




