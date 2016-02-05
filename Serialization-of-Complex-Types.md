This document discusses how complex objects are translated to and from VariantMaps.

Complex Structs are (de-)serialized to and from VariantMaps. If the Complex Struct
is sent/received during handshake, an additional key/value pair "MsgType" is added,
which contains the name of the complexStruct’s type – for example "ClientInitAck"
as String16 

##complexStruct ClientInitAck

|Field          |Type          |Description                                                                   |
|---------------|--------------|------------------------------------------------------------------------------|
|Configured     |`bool`        |Is set, if the core has at least one account and a storage backend is selected|
|LoginEnabled   |`bool`        |Specifies if clients can authenticate against the core                        |
|CoreFeatures   |`uint8`       |An int specifying the features the core supports                              |
|StorageBackends|`VariantList` |A VariantList of StorageBackends, see below                                   |

###complexStruct ClientInitAck.StorageBackend

|Field        |Type        |Description                                                |
|-------------|------------|-----------------------------------------------------------|
|DisplayName  |`string16`  |The name of the storage backend                            |
|Description  |`string16`  |A user-readable description                                |
|SetupKeys    |`StringList`|A list of keys that need to be set to configure the backend|
|SetupDefaults|`VariantMap`|The default values for each key                            |

##complexStruct CoreSetupData

|Field    |Type       |Description   |
|---------|-----------|--------------|
|SetupData|`SetupData`|The setup data|

###complexStruct SetupData

|Field               |Type        |Description                                                                                                          |
|--------------------|------------|---------------------------------------------------------------------------------------------------------------------|
|AdminUser           |`string16`  |The username of the new user                                                                                         |
|AdminPasswd         |`string16`  |The password of the new user                                                                                         |
|Backend             |`string16`  |The DisplayName of the selected backend.                                                                             |
|ConnectionProperties|`VariantMap`|The connection settings for the selected backend. The types of each value have to match the type of the default value|

##complexStruct CoreSetupReject

|Field|Type      |Description                                                                                    |
|-----|----------|-----------------------------------------------------------------------------------------------|
|Error|`string16`|The error message that will be displayed to the user as reason why configuring was not possible|

##complexStruct CoreSetupAck

This type contains no fields.