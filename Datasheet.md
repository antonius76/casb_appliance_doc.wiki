# ITRI CASB Appliance

![Proxy Deployment](https://github.com/antonius76/casb_appliance_doc/blob/master/artifact/img/Proxy%20Depolyment.png)

> "By 2022, 60% of large enterprises will use a CASB to govern some cloud services, up from less than 20% today".
> -- Gartner 2018

More and more data are flowing to Cloud storages and Cloud services for the benefits of high availability, high mobility and more. However, if data are confidential, it is necessary to consider their security. Therefore, **_Cloud Access Security Brokers_** (**_CASB_**) were born to take care of the security.

ITRI CASB Appliance is a prototype which works just like a CASB for cloud storages. In short, when deployed as a proxy, ITRI CASB Appliance
- **enforces encryption** on files flowing to cloud storage such as Amazon S3 and Azure Blob
- helps reduce IT cost on storage by securely leveraging Clouds while allowing **[selective retrieval]** even AES encryption is enforced
- enables **easy integration** to any application or CASB products based on the de facto S3 API

[selective retrieval]:(https://github.com/ITRI-ICL-DivX/casb_appliance/wiki/Datasheet#overhead-and-performance)

ITRI CASB Appliance is established 
- with a distinctive [**_Searchable Encryption_**(**_SE_**) **technology**](https://github.com/antonius76/casb_appliance_doc/wiki/Datasheet#saas-native-encryption-as-a-flagship-to-casb) that is able to selectively retrieve both **textual<sup>1</sup>** and **numerical<sup>2</sup>** data stored in Cloud.
- to help Taiwan local vendors to easily apply our **SE technology** to compete with worldwide leading CASB vendors.

> <sup>1</sup> ITRI CASB Appliance currently supports (wildcardized) keyword full-content search <br/><sup>2</sup> The search over numerical data can be added-on per request

ITRI CASB Appliance can be applied in variety of business such as [Startups], [enterprises] and [CASB vendors](https://github.com/ITRI-ICL-DivX/casb_appliance/wiki/Datasheet#for-potential-casb-players), to enjoy the offered [advantages](https://github.com/ITRI-ICL-DivX/casb_appliance/wiki/Datasheet#key-advantages). 

[Startups]:(https://github.com/ITRI-ICL-DivX/casb_appliance/wiki/Datasheet#for-startups)
[enterprises]:(https://github.com/ITRI-ICL-DivX/casb_appliance/wiki/Datasheet#for-large-enterprises)
[CASB vendors]:(https://github.com/ITRI-ICL-DivX/casb_appliance/wiki/Datasheet#for-potential-casb-players)

## For startups
ITRI CASB Appliance helps startups adopt _Cloud Storage Backends_, such as **AWS S3** and **Azure Blob** in order to avoid expensive procurement at risky stages. You don't have to worry about the security because all files are encrypted before uploading to the rented cloud storage. However, even being encrypted, files can still be easily and selectively retrieved by issuing queries to CASB Appliance with (wildcardized) keywords.

## For large enterprises
With an age-long history, large enterprises tend to have a large volume of data. Generally, such data are divided in tiers where the tier for oldest data is rarely accessed yet must to be archived for backup. 

ITRI CASB Appliance helps you **encrypt such backup** and store them to cheap and reliable _cold storages_ such as **AWS Glacier** or the like. Don't worry about the retrieval, ITRI CASB Appliance allows managers to locate what in want efficiently no matter how large the volume is. By querying keyword with wildcards, pattern search is achievable not only for file name, but also file content.

## For potential CASB players
ITRI CASB Appliance is made easy to be integrated with your CASB service. Specifically, it permits an easy integration to any system that already relies on the **de facto standard, S3 APIs**, for cloud storage, so as to enjoy the advantages.

## KEY ADVANTAGES
### SaaS-Native Encryption as a Flagship to CASB
According to Gartner's 2018 Magic Quadrant on CASB Market as shown below, it can be noticed that all CASB leaders in the market own **_SaaS-native encryption_** of some kind. It is so important that McAfee just acquired Skyhigh and own such patents to share and even lead the market.

![Gartner Magic Quadrant on CASB 2018](https://github.com/antonius76/casb_appliance_doc/blob/master/artifact/img/Gartner%20Magic%20Quadrant%20on%20CASB%202018.png)

SaaS-native encryption is a function-preserving encryption. Currently the most important function to be preserved is the **Searchability**, because each datum stored in Cloud must be retrieved easily. On this important function, the SaaS-native encryption is also known as **_Searchable Encryption_**.

### Why SaaS-Native Encryption and Why ITRI
> “Encryption and tokenization outside a SaaS application can affect functionality, … are not commonly used”. 
> -- Gartner 2018

Owning the SaaS-Native Encryption means flagship because only few CASB vendors achieve and enjoy it. A good CASB integration of it brings impact.

![SE Comparison between CASBs](https://github.com/antonius76/casb_appliance_doc/blob/master/artifact/img/CASB%20SE%20Comparison.png)

ITRI CASB Appliance is a turn-key solution which gives you that flagship and permits an easy integration to any system that already relies on the de facto standard, S3 APIs.

### Why the Option of “On-premises”
> “An on-premises appliance might be required for conformance with certain regulatory or data sovereignty rules, especially if in-line encryption or tokenization is performed” 
> -- Gartner 2018

The option of on-premises matters if, for security considerations, data (including the keywords you are using) have to be encrypted **before leaving** enterprise perimeter. 

As shown in the left of the following figure, in some application scenarios, data are to be stored in cloud storage and enterprise policy might require the enforcement of encryption over the data flowing out.

![On-premises Deployment](https://github.com/antonius76/casb_appliance_doc/blob/master/artifact/img/On-premises%20Deployment.png)

However, in some scenarios, even though the data do not leave the perimeter, stricter security policies could be enforced to prevent potential espionage.

### Overhead and Performance 
ITRI CASB Appliance, based on our own **SE technology**, only introduces **slight overhead**. As shown in the following experimental results, the **overhead** caused by our **SE** is low comparing to merely build indices in plaintext (NOT SECURE) for search.  

![Uploading Overhead](https://github.com/antonius76/casb_appliance_doc/blob/master/artifact/img/Upload%20Overhead.png)

> THE EXPERIMENT: Since the security proxy has to parse the textual content of uploaded files, the overheads of the CASB Appliance rather depend on the textual volume than file size. Thus, to evaluate overhead per textual volume, a PDF of a textbook is used as a baseline and segmented into copies of the first 8-page, 16-page, …, and  512-page. For each copy, uploading time is measured for three cases: 1) direct to S3, 2) via proxy with encryption, and 3) via proxy with encryption and SE enabled. With 1000 tests for each case, estimated overheads are shown. Note that, SE overhead is bounded by the number of unique keywords per file

However, comparing to existing wildcard SEs, our SE gives a **super fast search** no matter how large the data volume is. 

![Search Time](https://github.com/antonius76/casb_appliance_doc/blob/master/artifact/img/Search%20Time.png)

## CAN WE SIMPLY TRUST CLOUD STORAGE BACKENDS
Yes, you may, but at the same time, you RISK your success on the hands of others.

It is widely-accepted to model all cloud storage providers as **_semi-trusted_**, i.e. they always faithfully conduct required services but are also curious on the data stored there. Such a model is reasonable because **privilege staff** inside the services is able to peek at your data, even we assume the outside-hackers are perfectly blocked. ITRI CASB Appliance prevents such risk by enforcing encryption on all of your files without sacrificing the convenience.  

## HAVE TO TRIAL RIGHT NOW
It is easy to have a trial on the CASB Appliance and to have a taste on what it offers. Please follow the [instructions](https://github.com/ITRI-ICL-DivX/casb_appliance/wiki/Have-a-Trial-on-CASB-Appliance) to have a trial.
