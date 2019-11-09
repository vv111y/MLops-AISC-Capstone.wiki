# TemplateGuide


## Create Stack

To test out your template, open a shell in the directory where your template file is, run the following command:

    aws cloudformation create-stack --stack-name STACKNAME --template-body file://./YOURTEMPLATE.yaml

replacing \`STACKNAME\` AND \`YOURTEMPLATE.yaml\` with the appropriate names


## Delete Stack

TODO

We want to delete the resources so they don't clutter up our account. Deleting S3 buckets needs to be done differently. See \`/Source/utils.py\` for a code snip to remove all your buckets from your S3 account. 



