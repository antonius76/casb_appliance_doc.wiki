## Necessary Tools
### Java Rumtime Environment
We need **Java Rumtime Environment** (**JRE**) in this trial. Please make sure you have one to execute **JAR files**.

If you have not installed JRE yet, you can [get one](https://www.oracle.com/technetwork/java/javase/downloads/jre8-downloads-2133155.html).

### AWS Command Line (`awscli`)
To access Amazon S3 in a popular and generic way, we suggest you installing the _AWS Commnad Line Tool_ -- `awscli`. Since `awscli` uses standard S3 APIs, using it along with the CASB Appliance also tests the compatibility.

According to your operating system, please follow the following instructions to install `awscli`.

#### For Windows
You may install `awscli` by [MSI installer](https://docs.aws.amazon.com/en_us/cli/latest/userguide/install-windows.html#install-msi-on-windows) for Windows. However, there are [alternative ways](https://docs.aws.amazon.com/en_us/cli/latest/userguide/install-windows.html) to do the same.

#### For Linux
Though in some Linux distributions, you may use APT or YUM to install `awscli`, Amazon suggests using `pip` to get the latest version of it.

Here are the official [instructions](https://docs.aws.amazon.com/en_us/cli/latest/userguide/install-linux.html) to install `awscli` by `pip`.

## STEP 1: Direct access to a (compromised) S3 bucket
Now pretent you are a hacker or a privilage S3 staff who can access a user's S3 bucket. In fact, assume that you are secretly given an IAM token that is compromised by some source.

```
aws_access_key_id = AKIAJXHGZ7FQ7QAN2WSA
aws_secret_access_key = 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
```

`awscli` can use the token to access the corresponding bucket(s). Type `aws configure` and enter the compromised IAM token as shown below.
```
$ aws configure --profile hacked-iam
AWS Access Key ID [None]: AKIAJXHGZ7FQ7QAN2WSA
AWS Secret Access Key [None]: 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
Default region name [None]: 
Default output format [None]: 
```

Then you can access the hacked bucket which is associated with the IAM token. Assuming the bucket name is `hacked-bucket`, typing the following command list the content of the `hacked-bucket` for you. 
```
$ aws s3 ls s3://hacked-bucket --profile hacked-iam
```

You may notice that there is a file named `solrQuery.jar` which is an executable JAR for conducting query in this trial. Please download it by typing
```
$ aws s3 cp s3://hacked-bucket/solrQuery.jar . --profile hacked-iam
```
Then try to execute the JAR by
```
$ java -jar solrQuery.jar
```
You must notice that you are not able to execute it because the JAR file is actually encrypted, and thus is not executable at all. This is indeed how hackers and privilaged staff will encounter. The encryption preserves the privacy of the bucket owner, even the IAM token and the bucket are compromised. 

## STEP 2: Access the bucket as a legitimate user
Now let's see how a legitimate user, i.e. the data owner, can access the bucket.

Legitimate users access their buckets via the CASB Appliance, that uses a _CASB Token_ in place with their IAM token.
```
aws_access_key_id = XIpGQQqskv
aws_secret_access_key = LQRKh2Juil
```

Again, to ask  `awscli` to use the CASB Token, type `aws configure` again and enter the following.
```
$ aws configure --profile casb-token
AWS Access Key ID [None]: XIpGQQqskv
AWS Secret Access Key [None]: LQRKh2Juil
Default region name [None]: 
Default output format [None]: 
```

Now let's access the `hacked-bucket` again except this time we do it via the CASB Appliance.
```
$ aws --no-verify-ssl --endpoint-url=https://113.196.140.212:8080 s3api list-objects --bucket=hacked-bucket --profile casb-token
```
> Note that, the option `--no-verify-ssl` asks `awscli` to skip checking CASB Appliance's certificate becuase we do not provide. The option `--endpoint-url` lets you connect to an S3 endpoint that is not the default AWS.

Now you should see the same set of files again. Please ignore the warnings due to the option `--no-verify-ssl`.

Now, try to download the `solrQuery.jar` again except this time via the CASB Appliance.
```
$ aws --no-verify-ssl --endpoint-url=https://113.196.140.212:8080 s3 cp s3://hacked-bucket/solrQuery.jar . --profile casb-token
```

This time, you should be able to execute it because the file is decrypted on-the-fly during downloading.
```
$ java -jar solrQuery.jar --profile casb-token
```
After invoking the JAR with the option `--profile casb-token`, the right credential associated with the `casb-token` stored in the file `credential` in the folder `~/.aws` is probed. So you can then query with a correct credential.

For example, your query can be made for exact matching such as `Mark`. 

For a better user experience, CASB Appliance supports wildcard search which accepts query words containing `*` and/or `?`. For example, a query word `The*` looks for all files containing at least a word with the prefix `The`. However, unlike usual `*` which can works as arbitrary number of `?`, our `*` represents up to 3 `?` for both efficiency and security reason.


## STEP 3: Upload your own files for a taste
**WARNING: The bucket `hacked-bucket` is made for public trials. Please upload ONLY insentitive files for test purpose. The uploaded files might be accessed by other potential testers.**

The CASB Appliance currently supports almost all popular file formats. You may upload some of them for a taste.

For example, if you wants to upload a file named `test.docx` on your current folder, type

```
$ aws --no-verify-ssl --endpoint-url=https://113.196.140.212:8080 s3 cp test.docx s3://hacked-bucket/test.docx . --profile casb-token
```

The upload is via the CASB Appliance, so they are encrypted before uploading to the S3 bucket. Then you may either check if the uploaded file is really encrypted or check if you can locate the encrypted file by using SolrQuery as demonstrated in [the above step](https://github.com/ITRI-ICL-DivX/casb_appliance/wiki/Have-a-Trial-on-CASB-Appliance#access-the-bucket-as-a-legitimate-user).

> The **uploading via CASB Appliance** takes longer than direct upload to S3. This is becuase CASB Appliance makes **Secure Indices** by Searchable Encryption for each file. However, the downloading has no such overhead.  

## Does Secure Indices REALLY preserves Confidentiality?

Besides pretending hacking S3, let's assume a privilege to access the Solr which stores the mentioned **Secure Indices**. 

In this case you can peek whatever you want. The following command can retrieve as many as secure indices you want. Check to see if you can obtain any information useful from the **Secure Indices**.
```
$ curl 'http://113.196.140.212:8983/solr/select?q=*:*&start=0&rows=1000&wt=json&version=2&fl=keywords'
``` 
Or in Windows
```
$ curl "http://113.196.140.212:8983/solr/select?q=*:*&start=0&rows=1000&wt=json&version=2&fl=keywords"
```

# CONCLUSION
With the trial shown above, we know that CASB Appliance enforces encryption for users while allowing keyword search with wilcard * and ? supported. Being a legitimate user, we feel no different because same APIs were used and we know files are protected by encryption and we can query for them anytime from anywhere.

However, please tell me (antonius@itri.org.tw) about any problem you might encounter. Thank you for having the trial.
