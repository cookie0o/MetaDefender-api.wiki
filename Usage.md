# how to use

- First, get your API key from: https://metadefender.opswat.com/account
- import Package as `from MetaDefender_api import MetaDefender_api`

## Commands

### Apikey info
Response data see: [Documentation](https://docs.opswat.com/mdcloud/metadefender-cloud-api-v4#apikey-get)   
*Example:*   
```
from MetaDefender.api import MetaDefender_api

key      = "1234ABC"
output = MetaDefender_api.Apikey_info(key)

print (output)
```


### Apikey remaining limits
Response data see: [Documentation](https://docs.opswat.com/mdcloud/metadefender-cloud-api-v4#getapikey-remaining-limits)   
*Example:*   
```
from MetaDefender.api import MetaDefender_api

key      = "1234ABC"
output = MetaDefender_api.Apikey_remaining_limits(key)

print (output)
```


#### Fetch analysis result
Response data see: [Documentation](https://docs.opswat.com/mdcloud/metadefender-cloud-api-v4#file-lookupbydataid)   
*Example:*   
```
from MetaDefender.api import MetaDefender_api

key      = "1234ABC"
dataId   = "ZTE2MTIyNkhKeGs5WElSNHhIMVFGLVlUYk85LQ"
output = MetaDefender_api.Fetch_analysis_result(dataId, key)

print (output)
```


#### File Scanning
Response data see: [Documentation](https://docs.opswat.com/mdcloud/metadefender-cloud-api-v4#file-upload)   
*Example:*   
```
from MetaDefender.api import MetaDefender_api

key      = "1234ABC"
filepath = "your/file/path/ok.exe"
output = MetaDefender_api.File_Scanning(filepath, "", 1, 0, False, key)

print (output)

args:
  filepath
  samplesharing=1
  privateprocessing=0
  return_with_results=True
  password=""
  key
```


#### Hash Lookup
Response data see: [Documentation](https://docs.opswat.com/mdcloud/metadefender-cloud-api-v4#hash-lookup)   
*Example:*   
```
from MetaDefender.api import MetaDefender_api

key      = "1234ABC"
hash     = "6A5C19D9FFE8804586E8F4C0DFCC66DE"
output = MetaDefender_api.Hash_Lookup(hash, key)

print (output)
```





