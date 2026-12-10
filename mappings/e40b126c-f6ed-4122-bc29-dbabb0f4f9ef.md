# [Mappings](README.md): Google Workspace - context_aware_access

## Input Requirements

|Input|Value|
|-----|-----|
|Vendor|Google|
|Product|Google Workspace|
|Log Format|JSON|
|Event ID Regex Pattern|`context_aware_access-.*`|

## Record Output

|Output|Value|
|------|-----|
|Vendor|Google|
|Product|Google Workspace|
|Record Type|Authentication|

## Fields Mapped

|Cloud SIEM Schema Field|Original Record Key|Notes|
|----------------|-------------------|-----|
|action|events.name||
|application|event.parameters.CAA_APPLICATION||
|description|events.type||
|normalizedAction|events.name|This is a lookup field. More info to come in the catalog later...|
|resource|event.parameters.CAA_APPLICATION||
|sourceUid|id.uniqueQualifier||
|srcDevice_ip|ipAddress||
|srcDevice_uniqueId|event.parameters.CAA_DEVICE_ID||
|success|events.name|This is a lookup field. More info to come in the catalog later...|
|timestamp|id.time|We expect the original record value of `id.time` is in the format `yyyy-MM-dd'T'HH:mm:ss.SSSZ`|
|user_authDomain|ownerDomain||
|user_email|actor.email||
|user_userId|actor.profileId||
|user_username|actor.email|This is a split field. More info to come in the catalog later...|

