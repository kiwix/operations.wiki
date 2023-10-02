In order to access machines hosted by Wikimedia (mwoffliner machines), detailed instruction are provided here: https://wikitech.wikimedia.org/wiki/Help:Accessing_Cloud_VPS_instances

Our project is here: https://openstack-browser.toolforge.org/project/mwoffliner

Project members can grant access to other users on this portal: https://horizon.wikimedia.org/

SSH config to our machines (replace `<your_user>` by your SSH username):
```
Host bastion.wmcloud.org
    HostName bastion.wmcloud.org
    User <your_user>
    
Host mwoffliner1
    HostName mwoffliner1.mwoffliner.eqiad1.wikimedia.cloud
    ProxyJump <your_user>@bastion.wmflabs.org
    User <your_user>
Host mwoffliner2
    HostName mwoffliner2.mwoffliner.eqiad1.wikimedia.cloud
    ProxyJump <your_user>@bastion.wmflabs.org
    User <your_user>
Host mwoffliner3
    HostName mwoffliner3.mwoffliner.eqiad1.wikimedia.cloud
    ProxyJump <your_user>@bastion.wmflabs.org
    User <your_user>
Host mwoffliner4
    HostName mwoffliner4.mwoffliner.eqiad1.wikimedia.cloud
    ProxyJump <your_user>@bastion.wmflabs.org
    User <your_user>
Host wp1
     HostName mwcurator.mwoffliner.eqiad1.wikimedia.cloud
     ProxyJump <your_user>@bastion.wmflabs.org
     User <your_user>
```