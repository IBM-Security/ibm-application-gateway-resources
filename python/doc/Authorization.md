# Authorization

## Description

The `authorization` node defines the authorization rules.


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**include_query_string** | **bool** | Should query string parameters be considered when matching a request URL to an authorization rule?  | [optional] [default to True]
**rules** | [**list[AuthorizationRules]**](AuthorizationRules.md) | The gateway can apply authorization rules to incoming requests. These rules can be either:  - Defined directly in a &#x60;policies/authorization&#x60; entry. - Defined here in the &#x60;authorization&#x60; section and reference by name in a &#x60;policies/authorization&#x60; entry.  This entry defines authorization rules which can be referred to by name in a &#x60;policies/authorization&#x60; entry.  This entry is an array and can be used to specify multiple rules.  ### Rule Format  Authorization rules are composed of credential attributes and the following operators:  | Name | Values | | ---- | ------ | | logical operators | &#x60;and&#x60;, &#x60;or&#x60;, &#x60;not&#x60; | | multi-valued operators | &#x60;any&#x60;, &#x60;all&#x60; | | relational operators | &#x60;&#x3D;&#x60;, &#x60;!&#x3D;&#x60;, &#x60;matches&#x60;, &#x60;&gt;&#x60;, &#x60;&gt;&#x3D;&#x60;, &#x60;&lt;&#x60;, &#x60;&lt;&#x3D;&#x60;, &#x60;exists&#x60; |  Parenthesis can be used for controlling the order of evaluation.  Examples:  | Rule | Description | | ---- | ----------- | | &#x60;(any groupIds &#x3D; \&quot;administrator\&quot;)&#x60;                | Match when the user is in the &#x60;administrator&#x60; group. | | &#x60;(all authenticationLevels &gt;&#x3D; \&quot;2\&quot;)&#x60;               | Match when all credential &#x60;authenticationLevels&#x60; are at least level 2. | | &#x60;(attribute_a matches \&quot;a(?:bc)*\&quot;)&#x60;                | Match when the value of the credential attribute &#x60;attribute_a&#x60; matches the regular expression. | | &#x60;(level &gt;&#x3D; \&quot;2\&quot;) and (any groupIds &#x3D; \&quot;forbidden\&quot;)&#x60; | Match when the credential attribute &#x60;level&#x60; is at least level 2 and the user is in the &#x60;forbidden&#x60; group. | | &#x60;(not exists attribute_c)&#x60;                        | Match when the credential does not have an attribute named &#x60;attribute_c&#x60;. | | &#x60;(AZN_CRED_PRINCIPAL_NAME &#x3D; \&quot;user_a\&quot;)&#x60;            | Match when the credential attribute &#x60;AZN_CRED_PRINCIPAL_NAME&#x60; is equal to &#x60;user_a&#x60;. |  | [optional] 

[[Back to README]](../README.md)



