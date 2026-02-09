> [!WARNING]
> The WebGUI is currently in BETA status
>
> Open a bug report or feature request in [versitygw Issues](https://github.com/versity/versitygw/issues/new/choose) for any bugs or new feature requests

# Enabling VersityGW WebGUI
```
   --webui value                                     enable WebUI server on the specified listen address (e.g. ':7071', '127.0.0.1:7071', 'localhost:7071'; disabled when omitted) [$VGW_WEBUI_PORT]
   --webui-cert value                                TLS cert file for WebUI (defaults to --cert value when WebUI is enabled) [$VGW_WEBUI_CERT]
   --webui-key value                                 TLS key file for WebUI (defaults to --key value when WebUI is enabled) [$VGW_WEBUI_KEY]
   --webui-no-tls                                    disable TLS for WebUI even if TLS is configured for the gateway (default: false) [$VGW_WEBUI_NO_TLS]
```
The `--webui` option takes a `:<port>` or `<ip/name>:<port>` style option to specify listening interface/port for the webui. For example, if I want to enable the webui on port 7071, I could run the following:
```
versitygw --access test --secret test --iam-dir /tmp/gw --webui :7071 posix --versioning-dir /tmp/vers /tmp/gw
```

> [!NOTE]
> The WebGUI requires CORS Access-Control-Allow-Origin headers to be enabled. 
>
> If `--cors-allow-origin <url>` is not specifically set, then enabling `--webui <port>` will automatically enable `--cors-allow-origin *`

The CORS Access-Control-Allow-Origin headers must be set to the s3 endpoint URL or the wildcard (*).

# Login
To access the WebGUI, follow the URL from the port specification in a browser, such as [http://127.0.0.1:7071](http://127.0.0.1:7071) for the example above.

This will take you to a login window where you can enter the access/secret key credentials to login. Clicking the advanced options will allow specifying alternative s3/admin endpoints. The defaults are from the gateway hosting the WebGUI.

To logout once logged in, click on the "Sign Out" button in the bottom left.

<img width="463" height="608" alt="login" src="https://github.com/user-attachments/assets/dd3c1d62-c0c7-4109-a1f4-d36f23962e33" />

After logging in, the experience will depend on the role of the account used to login. An admin role will enable the administrative settings menus along with the explorer view that will be able to see all buckets. A user view will be limited to the explorer view only for buckets owned by that account.

# Admin Dashboard

The Dashboard is the initial landing page after login. This gives status of the gateway, users, buckets, etc. The menu on the left can be used to navigate to other WebGUI functionality. The "Dashboard", "Users", and "Buckets" navigation is only visible to admin role accounts. 

<img width="1254" height="980" alt="admin-dashboard" src="https://github.com/user-attachments/assets/35ca3912-cb0a-4e90-a2e0-b13cca6a5d61" />

# Admin Users

The Users page is for account management. Accounts can be created, modified, and deleted.

<img width="1255" height="984" alt="admin-users" src="https://github.com/user-attachments/assets/482c7100-3f78-4ac7-b517-466a50d40e25" />

Clicking on the `+ Create User` button will open a window to create a new user. The access and secret key can either be entered or automatically generated. The role must be selected from the drop down. In the advanced menu are optional settings for uid/gid/projectid for when these items are enabled for use in the backend.

<img width="500" height="527" alt="create-user" src="https://github.com/user-attachments/assets/8a75e76b-d011-4013-8542-6ffe967f1591" />

# Admin Buckets

The Buckets page is used by admins to change bucket ownership or create new buckets with a specified owner.

<img width="1254" height="982" alt="admin-buckets" src="https://github.com/user-attachments/assets/14ab6614-f926-439a-baf5-b2c0eef2f18e" />

# Admin Explorer

The Explorer page is enabled for both admins and users. However, admins will see all buckets in this view while users will only see buckets they own. The details of this view are provided in the Explorer section.

<img width="1252" height="690" alt="admin-explorer" src="https://github.com/user-attachments/assets/e99db171-2c72-4d0f-8c8d-480a56e1c8a1" />

# Explorer
## Buckets
The Explorer page at the top level shows all buckets that the current account owns (or all buckets if admin role). The table shows the bucket name, versioning status (enabled/disabled), object lock status (enabled/disabled), created time, and actions. For the actions, the following icons can be clicked on:
* info - display bucket information and tags, also able to set new tags
* policy manager - edit the bucket policy
* versioning - enable/suspend bucket versioning
* object lock - enable/update object lock configuration
* multipart uploads - list current outstanding multipart uploads for the bucket
* delete bucket - delete the bucket if empty

<img width="1252" height="553" alt="user-explorer-buckets" src="https://github.com/user-attachments/assets/c7e0968b-26f1-46bf-8789-ee4c3733efab" />

## Objects
Once a bucket is selected, the page drops into a folder based hierarchical view of the contents. New folders can be created within this explorer view. Objects can be uploaded and downloaded through the WebGUI. The object explorer gives the following information:
* Name - object name is the last component in the path. For example object dir1/dir2/file with be shown as the name "file" below the folders dir1/dir2/.
* Versions - there is a count of versions if more than one version exists, and this can be clicked on to list/download/delete the versions.
* Size - size of the object.
* Modified - time of modification.
* Class - storage class for object.
* Actions:
  * info - get detail object info, and optionally set new tags/metadata
  * download - download the object through the browser
  * delete - delete the object

<img width="1251" height="705" alt="object-explorer-versions" src="https://github.com/user-attachments/assets/6c3ed4b5-ef73-474a-96c1-11685dde9031" />

### Object versions listing:
<img width="868" height="563" alt="list-object-versions" src="https://github.com/user-attachments/assets/8f17c15b-f897-4115-ab2b-c32f3feb95a3" />

### Detailed object information:
<img width="744" height="776" alt="object-info" src="https://github.com/user-attachments/assets/92779571-b333-4731-86a4-e6560144d017" />
