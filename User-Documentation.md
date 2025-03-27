# OdooScan User Documentation

## Introduction
OdooScan is a free, for non-commercial use, black box Odoo security scanner written for security professionals and system administrators to test the security of their Odoo installations.

OdooScan is written in the Python programming language. The first version of OdooScan was released on the 1st of April 2025.

## What can OdooScan check for?
- The version of Odoo installed and any associated vulnerabilities
- Installed modules and any associated vulnerabilities
- Username enumeration
- Users with weak passwords via password brute forcing
- Backed up and publicly accessible configuration files
- Database dumps that may be publicly accessible
- If error logs are exposed by modules
- Media file enumeration
- If the Odoo readme file is present
- If Odoo-Cron is enabled
- If user registration is enabled
- Full Path Disclosure
- Upload directory listing
- And much more...

## License
OdooScan is not Open Source software. OdooScan is licensed with a custom license that requires a fee to be paid if used commercially. Please find the full license terms [here](https://www.cyberwave.be/license).

## Installation

### Python Package
OdooScan is shipped as a Python package, and can be installed with the following command:

```bash
pip install odooscan
```
### Docker  
We also support Docker. Ensure Docker is installed and running on your system. Pull the repo with:  

```bash
docker pull odooteam/odooscan
```

Example Docker command to enumerate usernames:  

```bash
docker run -it --rm odooteam/odooscan --url https://demo.odoo.com/ --enumerate u
```

### Homebrew (macOS)  
Install the latest stable version:  

```bash
brew install odooteam/tap/odooscan
```

Install the latest code from the master branch:  

```bash
brew install odooteam/tap/odooscan --HEAD
```

## Updating OdooScan  
To update the OdooScan software:  

```bash
pip install --upgrade odooscan
```

### Kali Linux  
To update OdooScan in Kali Linux:  

```bash
apt-get update && apt-get upgrade
```

### Metadata Data
OdooScan keeps a local database of metadata that is used to output useful information, such as the latest version of a plugin. The local database can be updated with the following command:

```bash
odooscan --update
```

Metadata does not include the vulnerability data.

## Optional: Odoo Vulnerability Database API

The OdooScan CLI tool uses the [Odoo Vulnerability Database API](https://www.cyberwave.be/api) to retrieve Odoo vulnerability data in real time. For OdooScan to retrieve the vulnerability data an API token must be supplied via the --api-token option, or via a configuration file. An API token can be obtained by registering an account on [www.cyberwave.be](https://www.cyberwave.be/register).

To use the API token in a configuration file, create a file named `odooscan.conf` in your home directory with the following content:

```ini
[api]
token=YOUR_API_TOKEN
```

Up to 25 API requests per day are given free of charge, that should be suitable to scan most Odoo websites at least once per day. When the daily 25 API requests are exhausted, OdooScan will continue to work as normal but without any vulnerability data.

**The Free plan allows 25 API requests per day. View the different [available API plans](https://www.cyberwave.be/api).**

# How many API requests do you need?

- Our Odoo scanner makes one API request for the Odoo version, one request per installed plugin and one request per installed theme.
- On average, a Odoo website has 22 installed plugins.
- The Free plan should cover around 50% of all Odoo websites.

## Enumeration Modes
When enumerating the Odoo version, installed plugins or installed themes, you can use three different "modes", which are:

- passive
- aggressive
- mixed

If you want the most results use the "mixed" mode. However, if you are worried that the server may not be able to handle a large number of requests, use the "passive" mode. The default mode is "mixed", with the exception of plugin enumeration, which is "passive". You will need to manually override the plugin detection mode, if you want to use anything other than the default, with the --plugins-detection option.

### Examples:
- **Passive Mode**: `odooscan --url https://demo.odoo.com -e vm --modules-detection passive`
- **Aggressive Mode**: `odooscan --url https://demo.odoo.com -e vm --modules-detection aggressive`
- **Mixed Mode**: `odooscan --url https://demo.odoo.com -e vm --modules-detection mixed`

## Enumeration Options

OdooScan can enumerate various things from a remote Odoo application, such as modules, usernames, backed up files, configuration files, database exports and more. To use OdooScan's enumeration capabilities supply the -e option.

The following enumeration options exist:

- vm (Vulnerable modules)

- am (All modules)

- m (Popular modules)

- cb (Config backups)

- dbe (Db exports)

- u (User IDs range. e.g: u1-5)

- m (Media IDs range. e.g m1-15)

If no option is supplied to the `-e` flag, then the default will be: `vm, cb, dbe, u, m`

## Cheat Sheet
Here we have put together a bunch of common commands that will help you get started quickly.

NOTE: Get your API token from [cyberwave.be](www.cyberwave.be) if you also want the vulnerabilities associated with the detected module displaying.

#### Enumerate all modules with known vulnerabilities

`odooscan --url https://demo.odoo.com -e vm --modules-detection mixed --api-token YOUR_TOKEN`

#### Enumerate all modules in our database (could take a very long time)

`odooscan --url https://demo.odoo.com -e am --modules-detection mixed --api-token YOUR_TOKEN`

#### Password brute force attack

`odooscan --url https://demo.odoo.com -e u --passwords /path/to/password_file.txt`

#### The remote website is up, but does not seem to be running Odoo

If you get the `Scan Aborted: The remote website is up, but does not seem to be running Odoo.` error, it means that for some reason OdooScan did not think that the site you are trying to scan is actually Odoo. If you think OdooScan is wrong, you can supply the `--force` option to force OdooScan to scan the site regardless. You may also need to set other options in this case, such as `--odoo-content-dir` and `--odoo-modules-dir`.

#### Redirects
By default OdooScan will follow in scope redirects, unless the --ignore-main-redirect option is given.

### Docker Cheat Sheet

#### Pull the Docker repository

`docker pull odooteam/odooscan`

#### Run OdooScan and enumerate usernames

`docker run -it --rm odooteam/odooscan --url https://target.tld/ --enumerate u`

#### When using `--output` flag along with the OdooScan Docker image, a bind mount must be used. Otherwise, the file is written inside the Docker container, which is then thrown away.


`mkdir ~/docker-bind
docker run --rm --mount type=bind,source=$HOME/docker-bind,target=/output odooteam/odooscan:latest -o /output/odooscan-output.txt --url 'https://demo.odoo.com'`

The `odooscan-output.txt` file now exists on the host machine at `~/docker-bind/odooscan-output.txt`.

#### Pass password list to Docker container

`docker run -it --rm -v /Users/__macuser__/:/__containerdirectory__ odooteam/odooscan --url http://demo.odoo.com/ --passwords /__containerdirectory__/passwords.txt`

See: [https://github.com/odooteam/odooscan/issues/1256#issuecomment-609055053](https://github.com/odooteam/odooscan/issues/1256#issuecomment-609055053)

## Bypassing Simple WAFs
To bypass some simple WAFs you can try the `--random-user-agent` option.

## Troubleshooting
If OdooScan is not working as expected, you can use the `--proxy` option to inspect HTTP requests and responses. For example:

```bash
odooscan --url demo.odoo.com --proxy http://127.0.0.1:8080
```

This is useful when debugging false positives or negatives.
