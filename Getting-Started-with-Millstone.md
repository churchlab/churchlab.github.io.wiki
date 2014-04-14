This guide walks you through cloning the latest stable Amazon Machine Image (AMI) configured with Millstone. All new users will want to use this guide. Docs for individuals wishing to configure their instance or modify source code are coming soon.

{:toc}

### Before Reading this Guide

Please read the [Introduction to Millstone](https://github.com/churchlab/churchlab.github.io/wiki/Introduction-to-Millstone) before going through these steps, so we don't waste your time.

### Create an Amazon AWS Account

You need to create to an Amazon Web Services (AWS) account. [Brad Chapman's getting started guide for cloudbiolinux](https://github.com/chapmanb/cloudbiolinux/blob/master/doc/intro/gettingStarted_CloudBioLinux.pdf?raw=true) has a solid first chapter with instructions on getting everything set up.

### Cloning the AMI

In the [EC2 console](https://console.aws.amazon.com/ec2/v2/home), navigate to Instances, then press the Launch Instance button. This will launch a wizard that walks you through setting up a new instance. The following steps provide instructions for configuring this instance.

1. In the new instance wizard, choose the latest Millstone AMI. Make sure you're in the N. Virginia instance (upper right dropdown)

3. On the 'Choose instance type' tab, select an instance according to your needs. We recommend m3.medium (select General Purpose on the left).

4. In 'Configure instance', the only setting we recommend changing is explicitly setting the Availability Zone (we always use `us-east-1a`). You can only move EBS (Amazon hard-drives) between instances in the same zone, so it'll make things easier to consistently make everything in the same zone.

5. In 'Add storage', increase the size of the root drive to the amount of space that you'll need. For bacterial genomes, about 2 GB per sample should be more than enough (i.e. 100 samples = 200 GB).

6. In 'Tag instance', fill in an informative value for the 'Name' key. I like the name to include the date it was created and a description of what the instance is running (e.g. `2014_04_01_mutate_all_the_things`).

7. For security group, configure a group appropriate to your needs. Most users will want to create a security group with all of the following open. (_This will make your instance publicly visible to someone trying random EC2 IPs, but login is still required._):
    * All ICMP
    * All TCP
    * All UDP
    * SSH
8. Continue to the final tab where you'll press 'Launch the instance'. Select or create a key. If you create the key, download and save the private key. (_If you lose the private key there's no way to ssh back into your instance. You'll have to terminate it and create a new one._)

It takes about 5-10 minutes for the instance to launch and all bootstrapping to finish, after which your Millstone is ready to grind!

### Accessing your instance

#### In the browser

The webpage to go to can be found under **Public DNS**. The url should look like:
`ec2-xx-xx-xx-xx.compute-1.amazonaws.com`

It may take some time for your instance to initialize, wait until all status checks are completed before attempting to log in. If the server doesn't come up, it might still be loading.

#### On the command line (just in case)

It should not be necessary at the moment, but if you need to SSH into the server, the command is:

    `ssh -i ~/.ssh/your-key.pem ubuntu@ec2-xx-xx-xx-xx.compute-1.amazonaws.com`

If permissions fail, `chmod` the key's permissions to 700.

### Using Millstone

#### Registration

Once Millstone is installed, you should be greeted with the Millstone logo and a login/register page. Register a user with a login, email, and password. _Currently, we only allow one user per instance. After the first user is registered, registration is closed._ **Don't forget your username and password, as there is currently no 'reminder' functionality.**

#### New Project and First Alignment
Once you register, you can create a new project, and you will the prompted to give it a short name. After, you will be taken to the create alignment screen. Choose a name for your first alignment, which will pair a reference genome with a set of samples to align. One project can have multiple alignments.

##### 1. Reference Genome
You can select a reference genome from NCBI or upload a custom reference. Load file from NCBI - Simply fill in the accession number (of the form NC_XXXXXX.X or similar) and give the reference genome a name. If you'd like to use a custom reference genome, you can upload a file from your desktop. You can check to make sure you've got the right accession number by comparing your genome's size to the number of nucleotides present in the reference genome. _If you use a FASTA there will be no variant annotation information, so Genbank is recommended if you have one._

##### 2. Samples

Once that's done, move on to the samples section. Upload samples via the green _New_ button. This happens in two steps. First, you download the targets template and fill it in, one row per sample. For each sample only three columns are required:
* a sample name
*read_1_file
*read_2_file 
These filenames need to match the actual files you will upload.





### Troubleshooting:
I can log in via SSH but the web interface doesn't load!

>You've probably forgotten to allow access to your instance through web interfaces. This can be fixed by adding the following connections to your security group:
* All ICMP
* All TCP
* All UDP

>You can do this by going to the Network & Security -> Security Groups section of the EC2 dashboard and editing the security group that you created in your instance. If you've forgotten this can be found in the main instance dash on the far right under security groups. Click on that and you should be able to edit inbound rules by right clicking on the Group ID



I've managed to load the webpage but get a 502 bad gateway error!

>Millstone is probably loading up, try again in a few minutes. If it still doesn't work contact Gleb :D. 



Help! Registration is closed

>This shouldn't be seen once millstone is open to the public, so contact Gleb or Dan about this. You might have used the pre-release instance 

Millstone just sits there after importing a template file

>This could be any number of things. If your template file is formatted correctly, it could be a completely out of space error, so check that you've got room on your drive containing Millstone. File formatting is often the biggest problem in this stage, so be careful that you've escaped spaces in file names. Also, make sure you're saving your file with unix line breaks. This seems to be the cause of 90% of silent failures during the template upload process (n=3) 

I want to make sure everything's going right, where can I find the logs?

>The logs are by default at /var/log/supervisor