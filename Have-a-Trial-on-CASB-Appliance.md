## Installing AWS Command Line (`awscli`)
To access Amazon S3 in a popular and generic way, we suggest you installing the _AWS Commnad Line Tool_, `awscli`. Since `awscli` uses standard S3 APIs, using it along with the CASB Appliance also tests the compatibility.

According to your operating system, please follow the following instructions to install `awscli`.

### Windows
You may install `awscli` by [MSI installer](https://docs.aws.amazon.com/en_us/cli/latest/userguide/install-windows.html#install-msi-on-windows) for Windows. However, there are [alternative ways](https://docs.aws.amazon.com/en_us/cli/latest/userguide/install-windows.html) to do the same.

### Linux
Though in some Linux distributions, you may use APT or YUM to install `awscli`, Amazon suggests using `pip` to get the latest version of it.

Here are the official [instructions](https://docs.aws.amazon.com/en_us/cli/latest/userguide/install-linux.html) to install `awscli` by `pip`.

## Direct access to a (compromised) S3 bucket
Now pretent you are a hacker or a privilage S3 staff who can access a user's S3 bucket. For this purpose, you are now given an IAM token which is assumed compromised.

```
aws_access_key_id = AKIAJXHGZ7FQ7QAN2WSA
aws_secret_access_key = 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
```

To ask  `awscli` to use the token, type `aws configure` and enter the compromised IAM token as shown below.
```
$ aws configure --profile hacked-iam
AWS Access Key ID [None]: AKIAJXHGZ7FQ7QAN2WSA
AWS Secret Access Key [None]: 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
Default region name [None]: 
Default output format [None]: 
```

Then you can access the hacked bucket which is associated with the IAM token. Assuming the bucket name is `hacked-bucket`, please type

```
aws s3 ls s3://hacked-bucket --profile hacked-iam
```
This lists the content of the `hacked-bucket` for you. 

You may notice that there is a file named `solrQuery.jar` which is an executable JAR for conducting efficient query. Please download it by typing


```
aws s3 cp s3://hacked-bucket/solrQuery.jar . --profile hacked-iam
```

Then try to execute the JAR by
```
$ java -jar solrQuery.jar
```

But you should not be able to execute it because the JAR file is actually encrypted. This is actually how hackers and privilaged staff will encounter, so as to preserve the privacy of the bucket owner, even the IAM token and the bucket are compromised. 

## Access the bucket as a legitimate user
Now let's see how a legitimate user, i.e. the data owner, can access the bucket.

In organization scenario, organization users access their buckets via the CASB Appliance, that will give them a _CASB Token_ in place with their IAM token.

To ask  `awscli` to use a CASB Token, type `aws configure` again and enter the following.
```
$ aws configure --profile casb-token
AWS Access Key ID [None]: XIpGQQqskv
AWS Secret Access Key [None]: LQRKh2Juil
Default region name [None]: 
Default output format [None]: 
```

Now again, let's access the `hacked-bucket`, but this time via the CASB Appliance.
```
$ aws --no-verify-ssl --endpoint-url=https://113.196.140.212:8080 s3api list-objects --bucket=hacked-bucket --profile casb-token
```

Now you should see the same set of files again.

Now, try to download the `solrQuery.jar` again but this time via the CASB Appliance.
```
$ aws --no-verify-ssl --endpoint-url=https://113.196.140.212:8080 s3 cp s3://hacked-bucket/solrQuery.jar . --profile casb-token
```

This time, you should be able to execute it because during downloading the file is decrypted on-the-fly.

```
$ java -jar solrQuery.jar --profile casb-iam
```

After invoking the JAR, the token associated with the `casb-iam` stored in the file `credential` in the folder `./aws` is probed. Then you can start query.

For example, your query can be made for exact matching such as `Mark`. For better user experience, CASB Appliance supports wildcard search which accepts query words containing `*` and/or `?`. For example, a query word `The*` looks for all files containing at least a word with the prefix `The`. However, unlike usual `*` which can works as arbitrary `?`, our `*` represents up to `?` for both efficiency reason and security reason. 


## Upload your own files for a taste
**WARNING: The bucket `hacked-bucket` is made for public trials. Please upload ONLY insentitive files for test purpose. The uploaded files might be accessed by other potential testers.**

The CASB Appliance currently supports almost all popular file formats. You may upload some of them for a taste.

For example, if you wants to upload a file named `test.docx` on your current folder, type

```
$ aws --no-verify-ssl --endpoint-url=https://113.196.140.212:8080 s3 cp test.docx s3://hacked-bucket/test.docx . --profile casb-token
```

The upload is via the CASB Appliance, so they are encrypted before uploading to the S3 bucket. Then you may either check if the uploaded file is really encrypted or check if you can locate the encrypted file by using SolrQuery as demonstrated in [the above step](https://github.com/ITRI-ICL-DivX/casb_appliance/wiki/Have-a-Trial-on-CASB-Appliance#access-the-bucket-as-a-legitimate-user).

> The **uploading via CASB Appliance** takes longer than direct upload to S3. This is becuase CASB Appliance makes **Secure Indices** by Searchable Encryption for each file. However, the downloading has no such overhead.  

## Does Secure Indices preserves Confidentiality?

Besides pretending hacking S3, let's assume a previliage to access the Solr which stored the mentioned Secure Indices. 














