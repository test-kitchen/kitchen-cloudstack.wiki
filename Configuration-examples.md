##  Multiple templates using same Service Offering

```.kitchen.yml``` example using CloudStack driver for multiple templates using same Service Offering.

``` yml
---
driver_plugin: cloudstack

driver:
  name: cloudstack

driver_config:
  cloudstack_api_key: [YOUR CLOUDSTACK API KEY]
  cloudstack_secret_key: [YOUR CLOUDSTACK SECRET KEY]
  cloudstack_api_url: http://<IP>:8080/client/api/
  require_chef_omnibus: latest
  cloudstack_zone_id: [ZONE ID]
  cloudstack_serviceoffering_id: [INSTANCE SERVICE OFFERING ID]
  cloudstack_network_id: [NETWORK ID FOR ISOLATED,SHARED OR VPC NETWORKS]
  cloudstack_userdata: "#cloud-config\npackages:\n - htop\n"
  cloudstack_project_id: [PROJECT_ID]

provisioner:
  name: chef_solo

platforms:
  - name: centos-6.5
    driver_config:
      cloudstack_template_id: [INSTANCE TEMPLATE ID for CENTOS]
  - name: ubuntu-14.04
    driver_config:
      cloudstack_template_id: [INSTANCE TEMPLATE ID for UBUNTU]

suites:
  - name: default
    run_list:
      - recipe[ntp::default]
    attributes:

```