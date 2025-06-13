AVD Netbox interfaces importer
=========

This role is meant as an example or starting point to integrate Netbox with AVD.

This role allows to pull interfaces data in AVD from netbox.

Port-channel are supported.  Make sure to assign your tag defined with the `target_tag` variable to the Port-Channel and member interfaces.

MLAG is not supported yet as Netbox does not have a great way to define those.

This role uses AVD network_ports data model ([here](https://avd.arista.com/5.4/ansible_collections/arista/avd/roles/eos_designs/docs/input-variables.html#network-ports-settings)).

The generated output uses `netbox_import` root key to allow the use of manually entered network_ports data model.  

To merge the role generated data and manually entered data, you can use inline Jinja.
Example:
```yaml
avd_network_ports:      <==== Manually entered data model
  - switches: [ dc2-leaf1 ]
    switch_ports: [ Ethernet4 ]
    description: host dc2-host1 Et1
    mode: access
    vlans: 100

netbox_import:          <==== Role output
  - switches: [ dc1-l2leaf1 ]
    switch_ports: [ Ethernet4 ]
    description: "test server"
    mode: access
    vlans: 100

network_ports: "{{avd_network_ports + netbox_import | default([])}}"     <==== Jinja to merge both data structures
```

Requirements
------------

arista.avd ansible collection
netbox.netbox ansible collection
pyavd python library

Role Variables
--------------

  netbox_url: Example: "https://oohv9917.cloud.netboxapp.com"
    
  netbox_token: Netbox API token
    
  target_tag: The tag you want to use on Netbox that will trigger this role.  Use the tag slug, not name.  Tag slugs are usually the same as the name but all lower case and spaces replaced with -.  Example: tag AVD_IMPORT slug is avd_import
  
  file_output: Dedicated file for network ports output in the group_vars structure.  Use absolute path or path relative to the playbook.  Example: "../inventory/DataCenter/group_vars/CONNECTED_ENDPOINTS/netbox_import.yml"


Dependencies
------------

None

Example Playbook
----------------

Including an example of how to use your role (for instance, with variables passed in as parameters) is always nice for users too:

    - name: Get interfaces from netbox
      hosts: localhost
      gather_facts: false
      roles:
         - avd_netbox_interfaces_importer
      # those can be entered in defaults/main.yml instead of the playbook
      vars:
        netbox_url: "https://oohv9917.cloud.netboxapp.com"
        netbox_token: "{{vault_netbox_token}}"
        target_tag: avd_import
        file_output: "../inventory/DataCenter/group_vars/CONNECTED_ENDPOINTS/netbox_import.yml"
        
Installation
------------

ansible-galaxy role install git+https://github.com/philippebureau/avd_netbox_interface_importer.git

License
-------

BSD

Author Information
------------------

Philippe Bureau
  - https://github.com/philippebureau
