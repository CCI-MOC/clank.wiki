## Github Repos
- Clank: [GitHub - CCI-MOC/clank: clankity clankity clankity clank](https://github.com/CCI-MOC/clank)
- giji-frontend: [GitHub - CCI-MOC/giji-frontend: GIJI  web client](https://github.com/CCI-MOC/giji-frontend)
- giji-backend: [GitHub - CCI-MOC/giji-backend: GIJI API Server](https://github.com/CCI-MOC/giji-backend)

- giji-rtwo: [GitHub - CCI-MOC/giji-rtwo: a unified interface into multiple cloud providers.](https://github.com/CCI-MOC/giji-rtwo)
- django-giji-auth: [GitHub - CCI-MOC/django-giji-auth: Support Keystone Auth in GIJI](https://github.com/CCI-MOC/django-giji-auth)

## GIJI Versions
* `giji-v29-changes` is the current stable version
* `giji-v30-changes` is still under testing.

Basically,  when there is a new upstream(Cyverse) version, we create a new branch and pull in the new upstream version and the current `giji-<upstream-version>-changes` version. 

## GIJI Server

Currently, the GIJI production server is running at `128.31.24.146`, the CICI project test server is running at `128.31.24.206`.

## GIJI file structure
- giji-backend: `/opt/dev/atmosphere/`
- giji-frontend: `/opt/dev/troposphere/`

## How to Deploy GIJI
#### We use clank to deploy GIJI. The VM you need should have:

- m1.large flavor at least
- Ubuntu 14.04 LTS. (Ubuntu 16 should also work, and I have a PR for using Centos 7, but nobody has reviewed it)
- a floating IP
- at least 20GB disk for testing.

#### Configure Clank
Follow the clank README: [GitHub - CCI-MOC/clank: clankity clankity clankity clank](https://github.com/CCI-MOC/clank).

Check the sample `variables.yml` file for details

#### Python Virtual Environment

Clank will install two virtual environments if it runs successfully. 

- /opt/env/atmo
- /opt/env/troposphere

Here are some useful `.bashrc` alias for the references.
```bash
alias aa='cd /opt/dev/atmosphere && source /opt/env/atmo/bin/activate'
alias tt='cd /opt/dev/troposphere && source /opt/env/atmo/bin/activate'
alias js='cd /opt/dev/troposphere/troposphere/static/js'
alias lre='service atmosphere restart'
alias atmo='cd /opt/env/atmo/lib/python2.7/site-packages/'
alias tropo='cd /opt/env/troposphere/lib/python2.7/site-packages/'
```

## Setup Backend and Frontend
After deploying, there are a few changes you need to make in the `local.py`

#### In the backend, change to:
- `ACCOUNT_CREATION_PLUGINS = [u'atmosphere.plugins.accounts.creation.DirectOpenstackAccount']`
- `AUTO_CREATE_NEW_PROJECTS = True`
- `ALLOCATION_SOURCE_COMPUTE_ALLOWED = -1`

#### In the frontend, change to:
- `SITE_TITLE= "GIJI"`
- `USE_ALLOCATION_SOURCES = True`

In short, `DirectOpenstackAccount` is a plugin that we are using so that we can use the keystone auth. when `ALLOCATION_SOURCE_COMPUTE_ALLOWED` sets to -1, it means unlimited.  

After you change everything, make sure you do `service atmosphere restart` to restart `nginx` (or just `service nginx restart`)

## Add Provider
Before you can login, you need to manually add a provider. 

```bash
* cd /opt/dev/atmosphere
* export DJANGO_SETTINGS_MODULE='atmosphere.settings'
* cd scripts/
* export PYTHONPATH=$PWD:$PYTHONPATH
* cd ../
* ./scripts/add_new_provider.py --fron-json /home/ubuntu/add-provider.json
```

For a sample of `add-provider.json`, you can take a look under the samples section.

## Cloud Dataverse
Basically, cloud dataverse sends over the container names in the URL parameter. So in the Django backend, we can have something similar to this (Thanks Sarah Ferry for providing the following script):

```python
import json
import requests  # http://docs.python-requests.org/en/master/
from datetime import datetime

# --------------------------------------------------
# Update the 3 params below to run this code
# --------------------------------------------------
dataverse_server = 'http://128.31.24.163:8080' # no trailing slash
api_key = <cloud-dataverse-api-key>
persistent_id_list = ["doi:10.5072/FK2/XSVFP8", "doi:10.5072/FK2/ATMF4Z"] #giji would get these passed in the url

info = {} # will be a dictionary formatted as {persistentId: {'containerName': containerName, 'title': title, 'files': {id1: name1, id2: name2, ...}, ...}, ...}

for persistent_id in persistent_id_list:
    # --------------------------------------------------
    # Get *latest version* of Dataset metadata using persistent Id
    # --------------------------------------------------
    # curl -H "X-Dataverse-key:$apiKey"  -X GET http://localhost:8080/api/datasets/:persistentId/versions/:latest?persistentId=$persistentId
    header = {'X-Dataverse-key': api_key}
    url_dataset = '{0}/api/datasets/:persistentId/versions/:latest?persistentId={1}'.format(dataverse_server, persistent_id)


    # -------------------
    # Make the request
    # -------------------
    print('-' * 40)
    print('making request: %s' % url_dataset)
    r = requests.get(url_dataset, headers=header)

    # -------------------
    # Print the response
    # -------------------
    print('-' * 40)
    print(r.json())
    print(r.status_code)

    container_name = r.json()['data']['storageIdentifier'].split(':')[-1]
    title = r.json()['data']['metadataBlocks']['citation']['fields'][0]['value']
    files = {} # dictionary formatted {id1: name1, id2: name2, ...}
    for file in r.json()['data']['files']:
        storageId = file['dataFile']['storageIdentifier']
        ident = storageId[storageId.rindex(':')+1:]
        files[ident] = file['dataFile']['filename']
    info[persistent_id] = {'containerName': container_name, 'title': title, 'files': files}

print(info)
```



## Samples
`add-provider.json`:

```json
{
  "admin": {
      "username": <your username>,
      "password": <your password>,
      "tenant": <your project name>
  },
  "credential": {
      "admin_url": "https://kaizen.massopen.cloud:35357/v3/",
      "auth_url": "https://kaizen.massopen.cloud:5000/v3/",
      "public_routers": "public_router",
      "network_name": "Public",
      "region_name": "MOC_Kaizen",
      "ex_force_auth_version": "3.x_password",
      "ex_force_base_url": "https://kaizen.massopen.cloud:8774/v2.1/"
  },
  "provider": {
      "public": true
  },
  "cloud_config": {
    "network": {
      "dns_nameservers": [
        "8.8.8.8",
        "8.8.4.4"
      ],
      "topology": "External Network Topology"
    },
    "user": {
      "admin_role_name": "admin",
      "user_role_name": "_member_",
      "domain": "default",
      "secret": "<REDACTED>"
    },
    "deploy": {
      "hostname_format": ""
    }
  }
}
```


`variables.yml`:

```
###############################
#0. Welcome to Clanks variables.yml configuration file!
#
# NOTE: There are a LOT of options available to you in this file!
# However, if you are just starting out with Clank, Atmosphere, and Troposphere
# you can go ahead and ignore the commented out sections of code.
#
# At a minimum, you should define the following:
# Section 1 - WORKSPACE, VIRTUAL_ENV_DIR
# Section 2 - Define the Authentication plugin you intend to use _OR_
#             set AUTH_MOCK_USER If you intend to skip the authentication check
###############################

###############################
#1. Required configuration
###############################
WORKSPACE: /opt/dev  #NOTE: This is where atmosphere/troposphere directories reside.
VIRTUAL_ENV_DIR: "/opt/env"  #NOTE: This is where atmosphere/troposphere virtualenv directories reside.

###
# SECRETS_REPO - This repo should contain the SSH Keys, TLS certificates, and an atmosphere-ansible directory (including hosts file and group_vars directory) that you intend to use when installing Atmosphere.
###
# SECRETS_REPO: "/path/to/secrets_repo/clank_init"


###
# ANSIBLE_HOSTS_FILE and ANSIBLE_GROUP_VARS_FOLDER are required if you intend on properly
# deploying to instances with Atmosphere.
#
# Don't have a hosts or group_vars file handy? We will generate one for you as part of the process.
# Before launching an instance, you will want to confirm:
# * The IP Address given to new instances is inside the range listed in the `hosts` file.
# * The group_vars for each group that matches the IP address range is valid for your cloud.
###
#ANSIBLE_HOSTS_FILE: "{{ SECRETS_REPO }}/atmosphere-ansible/hosts"
#ANSIBLE_GROUP_VARS_FOLDER: "{{ SECRETS_REPO }}/atmosphere-ansible/group_vars"

###
# SSH KEYPAIR - This public key will be used by Atmosphere to take over the deployment process once an instance has been launched and networked appropriately. After the key is injected in the instance and Atmosphere has run the instance deployment playbook in atmosphere-ansible, the instance will be made available to the user.
###
#GENERATE_SSH_CONFIG: False
#CREATE_SSH_KEYS: False
#DEPLOYMENT_KEYPAIR_NAME: atmosphere_keypair_1
#ID_RSA: "{{ SECRETS_REPO }}/atmosphere_keypair_1"
#ID_RSA_PUB: "{{ SECRETS_REPO }}/atmosphere_keypair_1.pub"

# By default, a self-signed TLS certificate will be deployed. Uncomment and populate one of the following sections to provide your own certificate, or use Let's Encrypt to automatically obtain and deploy a certificate.

# Bring Your Own Certificate
# TLS_BYO_PRIVKEY_SRC: "{{ SECRETS_REPO }}/example.com.key"
# TLS_BYO_CERT_SRC: "{{ SECRETS_REPO }}/example.com.crt"
# TLS_BYO_CACHAIN_SRC: "{{ SECRETS_REPO }}/example.com.cachain.crt"

# Let's Encrypt (will automatically obtain and deploy certificate)
# TLS_LETSENCRYPT_ENABLE: true
# TLS_LETSENCRYPT_EMAIL: "{{ ADMINS_EMAIL_TUPLE[0][1] }}"

###############################
# 2. Authentication:
# LDAP, JWT, and SAML are additional protocols that support Atmosphere API Only.
# Select *one* Authentication protocol from "Single Sign On Integrations"
###############################
AUTH_USE_OVERRIDE: True

#[MOCK] - Use this if you are a developer or evaluating Atmosphere
#############
# First, A WARNING about using Mock Authentication
# WARNING: You should only use Mock authentication in a secure environment.
# Running Mock authentication on an instance that is connected to the outside world
# would allow anyone who visits the webpage to create, edit, or destroy resources on an enabled cloud provider. You could additionally leak your credentials. USE AT YOUR OWN RISK.
#############
#AUTH_ENABLE_MOCK: True
#AUTH_MOCK_USER: "atmosphere_user"

#[OPENSTACK-KEYSTONE] - Use these variables to enable an experience that allows Identities to be authenticated/identified by 'auth_token' rather than password
AUTH_ENABLE_OPENSTACK: True
USE_LOGIN_SELECTION: True
KEYSTONE_SERVER: "https://kaizen.massopen.cloud:5000"
KEYSTONE_DOMAIN_NAME: "default"

#[LDAP]
# AUTH_ENABLE_LDAP: True
# LDAP_SERVER: ldap://ldap.server.org
# LDAP_SERVER_DN: ou=people,dc=LdapServer,dc=org

#[JWT]
# AUTH_ENABLE_JWT: True
# JWT_INSTALL: True
# JWT_PUBLIC_KEY: /path/to/jwt_public_key.pub
# JWT_CLIENT_KEY: 1nfmGUUfnxvJGoqsnlEWYdbucb8a
# JWT_CLIENT_SECRET: b0vqMKQVnPFMEq9dMcF_xGur7CIa

#[SAML] - Incomplete Auth. Ignore.
# SAML_SSO: ""
# SAML_SSO_KEYFILE: ""
# SAML_SSO_CERTFILE: ""
# SAML_IDP_URL: https://52.3.10.15:9563
# SAML_IDP_OAUTH_URL: https://52.3.10.15:9563/oauth2/token
# SSO_OAUTH_KEY: EJESpDRqUWEpNPYZhe6y_sxcUaEa
# SSO_OAUTH_SECRET: jBd5FovIXdVcuXWIjdewxLUN2iYa
# SAML_ENTITY_ID: atmomickey

###
#Single Sign On Integations: *Pick one*
###

#[CAS]
# AUTH_ENABLE_CAS: True
# CAS_AUTH_PREFIX: /cas
# CAS_SERVER: https://cas.server.org
# ATMO_OAUTH_CLIENT_KEY: oauth_client_key
# ATMO_OAUTH_CLIENT_SECRET: oauth_client_secret
# TROPO_OAUTH_CLIENT_KEY: troposphere_oauth_client_key
# TROPO_OAUTH_CLIENT_SECRET: troposphere_oauth_client_secret
# CAS_OAUTH_CLIENT_CALLBACK: "https://{{server_name}}/cas/oauth2.0"

#[GLOBUS]
# AUTH_ENABLE_GLOBUS: False
# GLOBUS_OAUTH_SERVER: ""
# GLOBUS_TOKENINFO_URL: "https://{{GLOBUS_OAUTH_SERVER}}/v2/oauth2/token/introspect"
# GLOBUS_TOKEN_URL: "https://{{GLOBUS_OAUTH_SERVER}}/v2/oauth2/token"
# GLOBUS_AUTH_URL: "https://{{GLOBUS_OAUTH_SERVER}}/v2/oauth2/authorize"
# ATMO_GLOBUS_OAUTH_ID: 1-2-3-4
# ATMO_GLOBUS_OAUTH_SECRET: 5678
# TROPO_GLOBUS_OAUTH_ID: 2-3-4-5
# TROPO_GLOBUS_OAUTH_SECRET: 6789
# GLOBUS_OAUTH_CREDENTIALS_SCOPE: auth:login
# GLOBUS_OAUTH_ATMOSPHERE_SCOPE: atmosphere:all

###############################
#3. GLOBAL OVERRIDES
###############################
#
###
# 3a. Site specific configuration
###
#
# SERVER_NAME: local.atmo.cloud # Domain name used for public services to know which domain they're running on
SERVER_NAME: 128.31.24.206
SITE_NAME: GIJI
SITE_FOOTER: Powered by MOC
ORG_NAME: MOC
# TIME_ZONE: America/Phoenix
# DEFAULT_EMAIL_DOMAIN: cyverse.org

# NOTE: At least one valid email is requried for admin. If given, this user will be emailed when errors occur in Atmosphere, Troposphere, and for user contact/feedback.
# ADMINS_EMAIL_TUPLE: [['Atmosphere Admin', 'valid-email@required'], ['Admin Two', 'valid-email@required']]

###
# 3b: Support
# Looking to separate support email from the Sys.Admin error emails?
# ATMO_SUPPORT_EMAIL_TUPLE: [['Support Team', 'valid-email@required'], ] # can have more than one
# SUPPORT_EMAIL: support-email@required
# SUPPORT_EMAIL_SIGNATURE: Support Team
# SUPPORT_LINKS: {'getting_started': "https://google.com/",'new_provider': "https://google.com"}

###
# 3c: Theme configuration
# Set custom colors and images for your instance of Troposphere leaving undefined will default to the Cyverse Troposphere theme.
###

###
# THEME_IMAGES_PATH, expects an absolute path to an images directory
# We recommend making a copy of the themeImagesDefault directory in Troposphere
# <projectDir>/troposphere/static/theme/themeImagesDefault
# Place it in an init directory and replace any image with a new image of equal size and name
# Uncomment the variable below.
###

#THEME_IMAGES_PATH: ""

###
# The Theme Colors below, expect hex color strings
# Change the look of Troposphere by defining your own colors
# Visit https://cyverse.github.io/cyverse-ui/ for more information on how these colors are used
###

#PRIMARY_ONE_COLOR: "#ed174b"
#PRIMARY_TWO_COLOR: "#46afc8"
#HEADER_BORDER_COLOR: "#ed174b"
#HEADER_LINK_COLOR: "black"
#PICKER_HEADER_COLOR: "#46afc8"
#HEADER_COLOR: "white"
#LINK_COLOR: "#46afc8"
#ACCENT_ONE_COLOR: "#46afc8"
#SUCCESS_COLOR: ""
#DANGER_COLOR: ""

###############################
#4. Optional Plugins
#   These features are NOT required to run Atmosphere+Troposphere
#   But they do make interacting with the UI easier for end-users.
###############################

###
# Gate One
###
# USE_GATE_ONE_API: False
# GATE_ONE_API_KEY:
# GATE_ONE_API_SECRET:

###
# Web Shell
###
# WEB_SH_ROUTE:
# WEB_SH_BASE_URL:
# WEB_SH_JS_FILE: "static/gateone.js"

###
# Web Desktop
###
# WEB_DESKTOP_ENABLED:
# Salts for signing/verifying authentication tokens and creating/decoding browser fingerprints
# WEB_DESKTOP_SIGNING_SALT: ""
# WEB_DESKTOP_FP_SALT: ""
# Shared secrets for signing/verifying authentication tokens and creating/decoding browser fingerprints
# WEB_DESKTOP_SIGNING_SECRET_KEY: ""
# WEB_DESKTOP_FP_SECRET_KEY: ""
# Troposphere feature flag to enable Web Desktop?
# WEB_DESKTOP_INCLUDE_LINK: False
# Should be set to "https://my-novnc-gateway-server.com/vncws"
# WEB_DESKTOP_PROXY_URL: ""
# Should be set to ".my-novnc-gateway-server.com", allows Troposphere to set a cross-domain cookie readable by your NoVNC gateway server
# WEB_DESKTOP_PROXY_DOMAIN: ""

###
# Guacamole
###
# GUACAMOLE_ENABLED:
# GUACAMOLE_SECRET_KEY: ""
# GUACAMOLE_SERVER_URL: ""

###
# VNC
###
# ATMOSPHERE_VNC_LICENSE: ""

###
# Logstash: ELK install required.
###
# LOGSTASH_HOST: ""
# LOGSTASH_PORT: ""

###
# Metrics: WeatherBalloon Server requried
###
# SHOW_INSTANCE_METRICS: False
# METRIC_SERVER:

###
# Badges:
###
# BADGES_ENABLED: False
# BADGE_SECRET: ""
# BADGE_HOST: ""
# BADGE_API_HOST: ""
# BADGE_SYSTEM_NAME: My_System
# BADGE_SYSTEM_SLUG: my_system

###
# Intercom:
###
# INTERCOM_APP_ID: ""
# INTERCOM_COMPANY_ID: ""
# INTERCOM_COMPANY_NAME: ""

###
# New Relic:
###
# NEW_RELIC:
#     LICENSE: ""
#     ATMO_LABEL: ""
#     TROPO_LABEL: ""
#     ENVIRONMENT: ""
#     BROWSER: 'partials/__new_relic_browser.html'

###############################
#4b. Optional Atmosphere Plugins
#   These features can enhance or modify existing behavior within
#   Atmosphere. For most users, the provided defaults will be fine.
###############################

# Machine validation plugin -- Determines what images are added to the Atmosphere image catalog.
# Default implementation allows all images into the catalog.
# MACHINE_VALIDATION_PLUGIN = "atmosphere.plugins.machine_validation.BasicValidation"

###############################
#5. App-specific overrides
###############################

#Specific overrides of group_vars/atmosphere go here:
# atmosphere_database_name: local_atmosphere
# atmosphere_github_branch: "master"
# atmosphere_uwsgi_processes: 4  # Strongly recommended for development
atmosphere_github_repo: "https://github.com/CCI-MOC/giji-backend.git"
atmosphere_github_branch: "giji-v30-changes"
atmosphere_uwsgi_processes: 4

#Specific overrides of group_vars/troposphere go here:
# troposphere_theme_name: troposphere_theme
# troposphere_github_branch: "master"
# troposphere_uwsgi_processes: 2 # Strongly recommended for development
troposphere_github_repo: "https://github.com/CCI-MOC/giji-frontend.git"
troposphere_github_branch: "giji-v30-changes"
troposphere_uwsgi_processes: 2

#Specific overrides of group_vars/atmosphere-ansible go here:
# atmosphere_ansible_github_repo: https://github.com/cyverse/atmosphere-ansible.git

###############################
#5. Overrides for Clank Execution
###############################
# Uncomment so that virtualenvs stick around after multiple deploys (much faster build time, sometimes causes pip package issues)
# REINSTALL_VENV: false

# Uncomment so that uwsgi automatically reloads when atmosphere/troposphere
# python code changes
# UWSGI_AUTORELOAD: true

# Uncomment in a development environment if you want to allow self-signed certs for nginx
# ENABLE_STRICT_TRANSPORT: false

# Uncomment for faster Clank run (you will not get very latest packages, do not use in production!)
# UPDATE_DISTRO: false

# Uncomment to install development python packages (this will only add
# additional packages to the set of production packages)
# INSTALL_DEV_REQUIREMENTS: true

# Uncomment so celeryd consumes less resources (fewer workers and processes)
# CELERYD_PRODUCTION_WORKER_SETUP: false

```