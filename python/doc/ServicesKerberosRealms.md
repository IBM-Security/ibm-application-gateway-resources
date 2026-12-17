# ServicesKerberosRealms


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **str** | The name of the Kerberos Realm being configured.  | [optional] 
**kdc** | **str** | The name or address of a host running a KDC for that realm. An optional port number, separated from the hostname by a colon, may be included.  | [optional] 
**properties** | [**list[ServicesKerberosProperties]**](ServicesKerberosProperties.md) | Advanced additional properties to be added to the Realm configuration. These properties correspond to the properties in the &#x60;[realms] &lt;realm name&gt;&#x60; section of &#x60;krb5.conf&#x60;.  | [optional] 
**hostname** | **str** | The hostname for this realm.  | [optional] 

[[Back to README]](../README.md)



