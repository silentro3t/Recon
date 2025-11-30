# THE ART OF WEB Reconnaissance
# Here is my Methodology for doing Web Security Testing. This is primarily a guide to help me remember the steps in doing Security Testing or Bug Bounty.
## #Domain Discovery

```bash
sudo apt install amass -y -----> install 

amass intel -org "Domain_Name" -v
amass intel -asn number -o output.txt -v
```

## #Subdomain Enumeration

```bash
sudo apt install  subfinder -y -------> install

subfinder -d Domain_name -o output.txt
mousepad /home/kali/.config/subfinder/config.yaml ----> api set 
```

```bash
amass enum -d Domain_name -o output.txt -v 

## Extracting Data

cat output.txt | grep -Eo "([a-zA-Z0-9.-]+\.)*Domain\.name"
cat output.txt | grep -Eo "([a-zA-Z0-9.-]+\.)*Domain\.name" | sort -u 
```

![image.png](attachment:7efa0185-67f4-476a-883a-b3a5aca211fe:image.png)

## #Subdomain Bruteforcing

```bash
sudo apt install seclists -y ----> install
#use wordlist file path ---> /usr/share/seclists/Discovery/DNS

#Bruteforce using ffuf

sudo apt install ffuf -y ----> install
ffuf -u "http://FUZZ.example.com" -w wordlist.path 

#Brutefoce using Gobuster

sudo apt install gobuster -y ---->install
gobuster dns -d Domain.name -w wordlist.path -o output.txt 

#Bruteforce using amass

amass enum -d Domain.name -brute -w wordlist.path -v

#Brutefoce using puedns
############# puredns Setup #################
sudo apt install golang -y 
sudo apt install massdns -y
git clone https://github.com/d3mondev/puredns
cd puredns
go build main.go
sudo mv main /bin/puredns 
cd home
wget https://github.com/six2dez/resolvers_reconftw/blob/main/resolvers.txt
##############################################

puredns bruteforce wordlist.path Domain.name --resolver resolvers.txt
puredns bruteforce wordlist.path Domain.name ----> Defult resolver use 
```

## #VHOST Enumeration

```bash
ffuf -u "http://Domain.com" -h "Host: FUZZ.Domain.com" -w wordlist.path -fs 7
```

## #Combining Tools

```bash
amass enum -d Domain.name -o output.txt -nocolor -v | grep -Eo '([a-zA-Z0-9.-]+\.)*Domain\.name' > output2.txt && subfinder -d Domain.name -o sub_output.txt && cat output2.txt sub_output.txt | sort -u > sorted.txt
```

## #Filtering out live subdomain

```bash
############### setup httpx #################
sudo apt install golang -y ---> install
wget https://github.com/projectdiscovery/httpx
cd httpx
cd cmd 
cd httpx
go build httpx.go
sudo mv httpx /bin/
#############################################

cat sub_output.txt | httpx -o httpx_output.txt
cat sub_output.txt | httpx -o httpx_output.txt -title
```

## #Screenshort

```bash
################### Aquatone setup ###################
git clone https://github.com/michenriksen/aquatone
cd aquatone 
go build main.go
sudo mv aquatone /bin/aquatone
#######################################################

$ cat targets.txt | aquatone
$ cat hosts.txt | aquatone -ports 80,443,3000,3001
```

## #Fine origin-ip address

```bash
wget https://github.com/christophetd/CloudFlair
sudo apt install python3 python3-pip
pip3 insatll -r requirements.txt
export CENSYS_API_ID=...
export CENSYS_API_SECRET=...
_____________________________________

python3 cloudflair.py domain_name.com   #ip_info: https://securitytrails.com/
                                        #More_infohttps://www.linkedin.com/posts/md-montashir-mobine-rifat_bugbounty-originip-recon-activity-7344675810609401856-7VPd?utm_source=share&utm_medium=member_desktop&rcm=ACoAADvJ8LAB8PbiuxLRUZJdOM2P1ygRtqLw8w8

#using nmap 

nmap -sV -sC domain_name.com -vv                                    
```

## #Using Nmap [port scan]

```bash
nmap -sV -sC -p- ip_address --script=vuln -vv
```

## #port scan Naabu

```bash
sudo apt install nabbu -y 
nabbu -l domain.txt -o output.txt -top-ports -v
```

## #content Discovery

```bash
dirsearch -u "doamin_url"
dirsearch -u "doamin_url" -x 403 401
dirsearch -u "doamin_url" --exclude-status=403,401
dirsearch -u "doamin_url" -w wordlist.path [seclists] ---->Bruteforce 
dirsearch -u "doamin_url" -w wordlist.path [seclists-common.txt] -r -x 403 -o output.txt ----> fine endfoint
---------------------------------------------------------------------------

#using Fuzz

ffuf -u "domain_name.com/FUZZ" -w wordlist [seclist-common.txt] | tee -a output.txt
ffuf -u "domain_name.com/FUZZ" -w wordlist [seclist-common.txt] -H "Header" # flag: -mc,-fs,-fc
ffuf -u "domain_name.com/FUZZadmin" -w wordlist [seclist-common.txt] Note:use Brupsuite
```

## #Passive Techniques

```bash
##################### Gau setup ############
git clone https://github.com/lc/gau
cd gau
cd cmd 
cd gau
go build main.go
sudo mv main /bin/gau
############################################

####################waybackurl setup##############
git clone https://github.com/tomnomnom/waybackurls
cd waybackurls
go build main.go 
sudo mv main /bin/waybackurls
```

## #Using all geturls

```bash
echo "domain_name.com" | gau > output.txt
cat output.txt | grep "=" | sort -u ------> parametar
_________________________________________________________

#Using waybackurls

echo "domain_name.com" | waybackurls > output.txt
cat output.txt | sort -u > sort_output.txt
```

## **#Combining tools**

```bash
echo "domain_name.com" | gau > gau_output.txt && echo "domain_name.com" | waybackurls > way_output.txt && cat gau_output.txt way_output.txt | sort -u > sort_output.txt 
```

## #Active scan [katana]

```bash
#################### setup katana ########################
git clone https://github.com/projectdiscovery/katana
cd katana
cd cmd
cd katana
go build main.go
sudo mv main /bin/katana
############################################################

katana -u "domain_name.com" -jc -d 4 -o output.txt
```
