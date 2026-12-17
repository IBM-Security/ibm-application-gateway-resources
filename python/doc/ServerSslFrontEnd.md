# ServerSslFrontEnd

## Description

Specifies the configuration the gateway server will use when securely communicating with clients. This configuration includes:

  - The certificate to be used for secure communication with clients.  If a certificate is not provided, the gateway will generate a self-signed certificate during bootstrapping.
  - The TLS protocols that are enabled for client communication.
  - Any additional server certificates which should be used for specific hosts using the `server name indication` (SNI) TLS extension.


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**certificate** | **list[str]** | PEM based personal certificate files which will be used when communicating with the client.  These certificate files should include the private key, a certificate signed with the private key, and the signer certificate or signer certificate chain (if required). If a certificate is not provided, the gateway will generate a self-signed certificate during bootstrapping.  | [optional] 
**tlsv10** | **bool** | A boolean which indicates whether or not TLS v1.0 is enabled.  | [optional] [default to False]
**tlsv11** | **bool** | A boolean which indicates whether or not TLS v1.1 is enabled.  | [optional] [default to False]
**tlsv12** | **bool** | A boolean which indicates whether or not TLS v1.2 is enabled.  | [optional] [default to True]
**tlsv13** | **bool** | A boolean which indicates whether or not TLS v1.3 is enabled.  | [optional] [default to True]
**sni** | [**list[ServerSslFrontEndSni]**](ServerSslFrontEndSni.md) | Specifies a list of SNI certificate to hostname mappings for the front end.  | [optional] 
**key_agreement** | **str** | Control the algorithms and parameters used in key agreement for TLSv1.2 and TLSv1.3.  If custom is specified, the &#x60;supported_groups&#x60; configuration  must specify the named groups to use in the key exchange.  For other entries, the named groups will be determined  automatically.  | [optional] [default to 'hybrid-pqc-supported']
**supported_groups** | **list[str]** | Control which named groups to allow in the TLSv1.2 and  TLSv1.3 key agreement. It is only used when &#x60;key_agreement&#x60; is set to &#x60;custom&#x60;. ### Supported Groups    - &#x60;ECDHE_X25519MLKEM768&#x60;   - &#x60;ECDHE_X25519&#x60;   - &#x60;ECDHE_SecP256r1MLKEM768&#x60;   - &#x60;ECDHE_SECP256R1&#x60;   - &#x60;ECDHE_SecP384r1MLKEM1024&#x60;   - &#x60;ECDHE_SECP384R1&#x60;   - &#x60;ECDHE_SECP521R1&#x60;   - &#x60;ECDHE_X448&#x60;   - &#x60;MLKEM768&#x60;   - &#x60;MLKEM1024&#x60;  ### Supported Groups for TLSv1.3 The following groups can only be configured when TLSv1.3 is enabled:    - &#x60;ECDHE_X25519MLKEM768&#x60;   - &#x60;ECDHE_SecP256r1MLKEM768&#x60;   - &#x60;ECDHE_SecP384r1MLKEM1024&#x60;   - &#x60;MLKEM768&#x60;   - &#x60;MLKEM1024&#x60;  | [optional] 
**fips_processing** | **bool** | A boolean which indicates whether FIPS 140 processing is enabled when communicating with clients. When enabled, FIPS 140 approved algorithms are used, and other parameters, such as the minimum key sizes, are restricted to FIPS 140 requirements. This setting does not control whether the cryptographic provider is FIPS 140 certified. See [fips_certified_provider](#server_ssl_front_end_fips_certified_provider) for that setting.   The FIPS 140 compliance level depends on the version of the cryptography provider in use. By default, this will be FIPS 140-3. If version 8 of the cryptography provider is used, due to TLS 1.1 or earlier being enabled, this will be FIPS 140-2. If this setting is not specified, the [SSL setting](#server_ssl) will be used.  | [optional] 
**fips_certified_provider** | **bool** | A boolean which indicates whether the FIPS 140 certified cryptographic provider is used when communicating with clients. This setting only has an effect when &#x60;fips_processing&#x60; is enabled for the front end. If set to &#x60;false&#x60;, the cryptographic provider used will not be FIPS 140 certified. If this setting is not specified, the [SSL setting](#server_ssl) will be used.  | [optional] 

[[Back to README]](../README.md)



