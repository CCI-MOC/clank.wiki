## Atmosphere Deployment from Scratch in Engage1 Environment

### Environment Setup
* Opened an account with two projects in Engage1 environment (July 22nd)
* Opened port 22 (SSH) in the security rule for 155.41.0.0/16 (July 22nd)
* Launched an instance with ubuntu 14.04 LTS image associated with public network and default sec group (July 22nd) 


### Deployment Steps
1. Follows the steps in the [Clank README](https://github.com/iPlantCollaborativeOpenSource/clank)
2. Using the `variable.yml` file that has been used in previous Atmosphere server configuration.
3. Make sure change to the branch `v2.0`, we are not using the master branch 


### Process
1. copy the previous `moc.variables.yml` file to the new instance in engage1
2. install all dependencies required by the clank
3. copy `dist_files/hosts.dist` to the same directory as `hosts`, required by the clank


### Problems

11.  Problem: `ImportError: cannot import name celery_logger` (09 2016)
    * Solution: Be sure to activate your virtual environment and run your call inside `./manage.py shell` If you are running an external script from the `scripts` directory, be sure to include: 
    * `export PYTHONPATH=$PWD:$PYTHONPATH # assuming $PWD = /opt/dev/atmosphere export DJANGO_SETTINGS_MODULE='atmosphere.settings' ./scripts/...`

10. Async task workers aren’t running (8.24 2016)
    * `service celeryd start` should fix the problem

9. Doesn't have an allocation strategy assigned (08 2016)
    * `Identity Membership` and have the allocation strategy assigned there in the users (See pinned item in Slack)

8. Fail to login as a single mock user (08 2016)
    * make sure the user doesn't exist in the OpenStack previously 

7. Fail to add a LDAP user (07 2016)
    * make sure in `/opt/dev/atmosphere/atmosphere/settings/local.py`, the `ATMOSPHERE_KEYPAIR_NAME` has a name
    * added that as `atmosphere-lucas`

6. Fail to add OpenStack provider (07 2016)
    * `./scripts/add_new_provider.py --help`
    * `./scripts/add_new_accounts.py --help`
    * make sure the user account associated with the provider is an admin user

5. Django admin site cannot be accessed (07 2016)
    * `python manage.py shell`
    * `from core.models import AtmosphereUser`
    * `user = AtmosphereUser.objects.first()`
    *  Or `user = AtmosphereUser.objects.get(username="xxx")`
    * `user.set_password("raw_password_text")`
    * `user.is_superuser = True`
    * `user.is_staff = True`
    * `user.save()`

4. 502 Bad Gateway Nginx (07 2016)
    * restart Atmosphere service would fix this problem. Clank Github issue 45 explains this. 

3. Not loading the Troposphere UI (07 2016)
    * `cd /opt/dev/troposphere`
    * `source /opt/env/troposphere/bin/activate`
    * `make dev`
    * `service atmosphere restart` 

2. After finishing the installation through clank, Atmosphere UI doesn't show up and it has no upstream while calling `nginx` (07 2016)
    * Fix the problem by `cp /etc/ssl/certs/self-signed.crt /etc/ssl/certs/self_signed_combined.crt`.

1. `SSLSERVER` problem: (07 2016)
    * Fix `sslserver` problem by `pip install -r dev_requirements.txt` inside the `atmo` virtualenv



### Setup:
    * cd /opt/dev/atmosphere
    * export DJANGO_SETTINGS_MODULE='atmosphere.settings'
    * cd scripts/
    * export PYTHONPATH=$PWD:$PYTHONPATH

### Engage1 SSL certs:
    * http://askubuntu.com/questions/73287/how-do-i-install-a-root-certificate
    * python -m requests.certs and find the directory
    * copy over the rootCA content in that file.

### Debug
    * from service.tasks.monitoring import monitor_machines_for, monitor_sizes_for  monitor_machines_for(provider.id) monitor_sizes_for(provider.id)
    * Check logs/atmosphere.log


### Terms
    * When talking about the term `project`, make sure to specify: 
    -Atmosphere project (Created in the Troposphere UI, a "Meta-container" to help users organize instances, volumes, etc.) 
    -OpenStack project (Part of the required credentials for doing things in the cloud — This should be created automatically by Atmosphere *or* explicitly created and added to Atmosphere (via REPL or editing existing credentials).. )

### GLOBUS
    * "GLOBUS_OAUTH_CREDENTIALS_SCOPE": 'auth:login',
    * "GLOBUS_OAUTH_ATMOSPHERE_SCOPE": 'urn:globus:auth:scope:use.jetstream-cloud.org:all openid email profile',
    * "GLOBUS_TOKEN_URL": 'https://auth.globus.org/v2/oauth2/token',
    * "GLOBUS_TOKENINFO_URL": 'https://auth.globus.org/v2/oauth2/token/introspect',
    * "GLOBUS_AUTH_URL": 'https://auth.globus.org/v2/oauth2/authorize',

### Tips

    * When you are trying to find something in the linux: `find / -xdev -type f -print0 | xargs -0 grep -H "800x600"`
    * Or apt install ack-grep
    * Grep and Replace all: find -type f -exec sed -i 's/128.52.63.146/128.31.22.8/g' {} \;

### APIs

    * from core.models import Identity
    * from service.driver import get_esh_driver, get_account_driver
    * ident = Identity.objects.get(provider__id=4, created_by__username='<YOUR_USERNAME_HERE>')
    * accounts = get_account_driver(ident.provider)
    * accounts.delete_user_network(ident)

    * password = ident.credential_set.get(key='secret')

### Single Request

    * sudo echo "options single-request" > /etc/resolvconf/resolv.conf.d/tail && sudo resolvconf -u

### Libcloud Error

    * /opt/env/atmo/lib/python2.7/site-packages/libcloud/compute/drivers/openstack.py
    Change to: networks = [{'uuid': network['network']['id']} for network in networks]

