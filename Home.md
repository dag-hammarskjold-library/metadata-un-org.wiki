## Components ##
To understand how to install and support this application, here's a little bit of information about the software stack for the current deployment and the interactions between components. This is not a full set of deployment instructions, but should give you a sense of how the components work.

**Hosting**: Amazon EC-2 accessible via ssh for management, or http for web based read-only access.

**OS**: Linux (Amazon Linux 2 AMI)

**Init Service**: systemd `/etc/systemd/`

**Web Server**: nginx

`sudo systemctl start|stop|status nginx`

**Application Server**: gunicorn (init script named metadata)

`sudo systemctl start|stop|status metadata`

**Search Server**: elasticsearch

`sudo systemctl start|stop|status elasticsearch`

**Application Framework**: Flask, main application named metadata

`export FLASK_APP="metadata"`

**Persistent Cache**: MongoDB Atlas. Look in our SSM Parameter Store for the connection string.
```
#from metadata/thesaurus/config.py
client = boto3.client('ssm')
connect_string = client.get_parameter(Name='undhl-issu-connect')['Parameter']['Value']
```

**Installed Ontologies**
Provided as separate blueprints:
* Thesaurus (http://metadata.un.org/thesaurus)
```
# from metadata/thesaurus/config.py
endpoint = client.get_parameter(Name='PoolPartyAPI')['Parameter']['Value']
username = client.get_parameter(Name='PoolPartyUsername')['Parameter']['Value']
password = client.get_parameter(Name='PoolPartyPassword')['Parameter']['Value']
project_id = '1E033A6C-8F92-0001-A526-1F851B2230F0'
````
* SDG (http://metadata.un.org/sdg)
```
# from metadata/sdg/config.py
endpoint = client.get_parameter(Name='PoolPartyAPI')['Parameter']['Value']
username = client.get_parameter(Name='PoolPartyUsername')['Parameter']['Value']
password = client.get_parameter(Name='PoolPartyPassword')['Parameter']['Value']
project_id = '1E14D161-1692-0001-C5E4-4AF2A7E36A50'
```

**Deploy path**, in case you need to update: /var/www/metadata-un-org

```
sudo su - metadata
cd /var/www/metadata-un-org
git pull
```
And then restart both nginx and metadata.

If necessary:

`pip install -r requirements`

And then restart both nginx and metadata.

### Translations ###
`sh init-translations.sh` initializes the translation system. It's already been run for this application and shouldn't need to be run again (though if we need to add languages later, that's something to consider).

`sh update-translations.sh` will do two things:
1. First, it extracts from the code all of the untranslated strings that are marked with, e.g., `_('translate me')` or `gettext(u'translate me')`. It writes these strings into the messages files in the various language folders, e.g., `metadata/translations/en/LC_MESSAGES/messages.po`, which can then be passed to translators for translation. 
2. Once the translations are entered into the messages.po files corresponding to all of the languages you want to translate, if you run the script again, it will also compile the translated strings into the global messages file to enable the multilingual features of the site.

Summary: execute script, provide translated text, execute script again.

## Repopulate term entry in persistent cache ##
The persistent cache is a MongoDB that needs to be updated. Fortunately there is an endpoint for this, which you can access programmatically or through a tool such as PostMan.



## To be documented ##
* Update and deploy translations
* Re/index term for searching
* Repopulate term entry in persistent cache
