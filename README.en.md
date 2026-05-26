# AWS administration and automation with Python

This repository provides an interactive development environment designed to learn, practice, and develop automation scripts on Amazon Web Services using the Python programming language and the official boto3 development library.

## Problem solved

When starting with cloud development and infrastructure as code, developers and system administrators often face difficulties setting up local environments, understanding AWS authentication flows, and structuring practical scripts for daily tasks.

This project addresses these challenges by offering:
- A preconfigured environment containing the installation tools needed for the AWS command line interface.
- A structured set of common cloud administration challenges organized in a Jupyter notebook to facilitate step-by-step interactive learning.
- Practical and structured examples that reduce the learning curve for the boto3 library.

## Technologies used

The project is built on top of the following technologies and tools:
- **Python**: the main programming language used to write the automation scripts.
- **Boto3**: the official AWS SDK for Python, which allows programmatic interaction with AWS services such as S3, EC2, IAM, and CloudWatch.
- **Jupyter Notebook**: an interactive tool that allows running individual code cells and documenting the development process in real time.
- **AWS CLI v2**: the AWS command line interface, whose packaged version is included in the repository to facilitate installation in local or containerized environments.

## Specific use cases

This repository is ideal for the following practical scenarios:
- **Data backup**: creating automated backups of local folders by uploading them to Amazon S3 buckets organized by date.
- **Resource monitoring**: inspecting and displaying the current status, instance type, and public IP addresses of Amazon EC2 virtual instances.
- **Maintenance and cleanup**: automatically deleting old or obsolete objects in Amazon S3 to optimize storage costs.
- **Identity management**: bulk provisioning of users in AWS Identity and Access Management, attaching security policies, and generating access keys.
- **Auditing and inventories**: generating detailed reports in JSON format containing the complete list of active resources in the AWS account.

## When to use this repository

You should use this repository if you find yourself in any of the following situations:
- **Learning phase**: you want to learn how to use the AWS SDK for Python through guided, hands-on exercises.
- **Template preparation**: you need a structured codebase to write quick maintenance scripts in AWS.
- **Testing in isolated environments**: you are working in limited virtual environments like GitHub Codespaces or AWS Cloud9 and need to install the AWS CLI and dependencies quickly.

## Repository structure

The repository contains the following main components:
- **ejercicio.ipynb**: a Jupyter notebook containing the description and code cells prepared to solve the seven practical automation exercises.
- **mex-30sdk.ipynb**: a blank notebook template that can be used for custom testing or additional notes.
- **aws**: a folder containing the executable files and scripts required to install the AWS command line interface on supported operating systems.
- **awscliv2.zip**: a compressed archive with the official AWS CLI distribution ready to be unpacked and installed.

## Installation and configuration

Follow these steps to configure your development environment locally or in the cloud.

### Prerequisites

Ensure you have the following on your system:
- Python 3.8 or higher installed.
- An active AWS account with valid credentials that have read and write permissions for the services involved.

### AWS command line interface installation

If you do not have the AWS CLI installed, you can use the local installer included in the repository:

1. Unpack the archive if necessary or navigate to the folder:
   ```bash
   cd aws
   ```
2. Run the installation script:
   ```bash
   sudo ./install
   ```
3. Verify the correct installation of the tool:
   ```bash
   aws --version
   ```

### Python dependencies installation

To run the interactive notebooks, install the boto3 library and the Jupyter environment:

```bash
pip install boto3 notebook
```

### AWS credentials configuration

Before running the notebooks, configure your access credentials so that the boto3 library can authenticate with AWS securely:

```bash
aws configure
```

The command will prompt you for the following information:
- AWS Access Key ID
- AWS Secret Access Key
- Default region name (for example, us-east-1)
- Default output format (for example, json)

### Usage of Jupyter notebooks

Once everything is configured, start the Jupyter server in the root of the repository:

```bash
jupyter notebook
```

Click on the `ejercicio.ipynb` file in your browser's interface to start programming your solutions.

## Included exercises

The main practice file includes step-by-step instructions to develop the following:

1. **S3 file upload automation**: developing functions to upload, list, and download specific files from Amazon S3.
2. **Automatic backup system to Amazon S3**: scanning a local directory and uploading its files to a structured path with the current date.
3. **EC2 instance monitor**: retrieving and displaying key data such as the ID, state, type, and public IP of compute instances in a readable format.
4. **Bucket automatic cleanup**: filtering S3 objects older than 30 days for subsequent secure deletion.
5. **Alerts with Amazon CloudWatch**: recording and sending performance or custom metrics directly from the Python code.
6. **IAM automatic user generator**: automated provisioning of users, linking access policies, and creating security keys for new team members.
7. **AWS resource inventory**: generating a detailed file named `aws_inventory.json` that consolidates the EC2 instances, S3 buckets, and Lambda functions of the account.
