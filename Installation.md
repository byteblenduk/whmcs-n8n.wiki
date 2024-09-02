# Installing the Custom WHMCS Provisioning Module

This guide will walk you through the process of installing the custom WHMCS provisioning module. Follow the steps below to ensure a smooth installation.

## Prerequisites

Before you begin, ensure that you have the following:

- Access to your WHMCS installation directory.
- Administrator privileges to upload files to your WHMCS server.
- The latest version of the custom provisioning module in a `.zip` format.

## Step 1: Download the Module

1. Download the latest version of the custom WHMCS provisioning module from the [Releases Page](https://github.com/byteblenduk/whmcs-n8n/releases).
   - The module is packaged in a `.zip` file. Save this file to your local machine.

*Note: Replace `#` with the actual link to your releases page when available.*

## Step 2: Extract the Files

1. Extract the contents of the downloaded `.zip` file.
   - You should see a folder containing the module files.

## Step 3: Upload the Module to WHMCS

1. **Connect to your WHMCS server** using FTP, SFTP, or your preferred file manager.
2. Navigate to the following directory in your WHMCS installation: `modules/servers/`
3. **Upload the extracted module folder** (from Step 2) into the `/servers/` directory.
- After uploading, the module folder should be accessible at:
  ```
  /modules/servers/n8n/
  ```


## Step 4: Create a Product/Service

1. Navigate to `Setup > Products/Services > Products/Services`.
2. Click **Create a New Product**.
3. Select the appropriate **Product Group** and fill in the required details.
4. Under the **Module Settings** tab, select the custom module from the dropdown.
5. Configure any additional settings as required for the module.
6. Click **Save Changes** to create the product.

## Step 5: Test the Module

1. Once configured, perform a test order to ensure the module functions correctly.
2. Check the module logs for any errors or issues during the provisioning process.

## Step 6: Troubleshooting and Support

- If you encounter any issues during installation or configuration, refer to the module's documentation or contact support.
- Ensure that your server meets all the requirements for the module to function properly.

## Conclusion

By following these steps, you should have successfully installed and configured the custom WHMCS provisioning module. You can now use it to provision services automatically through your WHMCS system.

[Download the latest release here](https://github.com/byteblenduk/whmcs-n8n/releases)
