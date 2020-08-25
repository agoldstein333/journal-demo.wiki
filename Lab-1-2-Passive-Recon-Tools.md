# Lab 1_2 Passive Recon Tools
Passive Recon is used to gather information from a target **without directly connecting to the target systems**
## TheHarvester
Included in Kali - allows for command line queries of public resources like LinkedIn, Twitter, search engines
* Useful Links
  * [Kali theHarvester Page](https://tools.kali.org/information-gathering/theharvester)
  * [Using theHarvester](https://thecybersecurityman.com/2018/08/01/pentest-edition-using-theharvester-to-gather-e-mail-accounts-subdomains-hosts-linkedin-users-banner-information-and-more/)
* Usage in Lab
  * switches "-b" for resource to query (e.g. linkedin, google) , "-d" domain to query for, "-l" limits the query #
  * example <pre> theharvester -b twitter -d champlain.edu -l 500 </pre>
* Issues in Lab
  * Google stopped returning results as it seems that the large number of queries was flagged.  When opening a browser and doing a search, I was presented with a CAPTCHA

## NETCRAFT

## Metagoofil
![image](https://user-images.githubusercontent.com/54895062/91188962-e1396b00-e6bf-11ea-8ef9-fa6a6b1a28e6.png)