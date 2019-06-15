## FileCrypt.containerMyFolder(apikey,state=None,groupid=None)

Returns a short list of your own folders filtered by state (if passed as parameter).<br>
Please note every Object child of the container-Node starts with a trailing _

# Arguments:

**apikey**: Your ApiKey from FileCrypt

**state**(optional): filter by state of your folders. Allowed values: "unchecked", "ok", "uncheckable", "error", "offline", "partial"

**groupid**(optional): filter for specified group

# Response:

https://filecrypt.cc/docs/index.htm#api-Container-myfolder