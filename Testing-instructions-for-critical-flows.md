## Plugin Installation, Activation & Removal

### Upload plugin zip file

In this test we will make sure that plugin can be uploaded to the test site via a zip file.

**Test Steps**
1. Download .zip file from https://github.com/10up/publisher-media-kit
2. Login to the test site and from within the WP dashboard menu, select Plugins > Add new. 
3. Use the upload option and select the .zip file from your computer
4. Once the upload is complete, no errors should appear.

**Expected Result:**
* The zip file should successfully upload to the test site.

----
### Activate plugin

Activate the plugin on the test site

**Test Steps**
1. Go to Plugins > Installed Plugins
2. Click on the activate link under the Publisher Media Kit
3. Check that the relevant plugin information appears, i.e. Descriptions ,Version and Support links.

**Expected Result:**
* The plugin should activate with no errors and the Site Kit module should appear at the top of the plugins page 
* Media Kit Page should be created under the pages.

----
### Deactivate the plugin

Deactivate the Site Kit plugin.

**Test Steps**
1. Go to Plugins > Installed Plugins within the WordPress dashboard
2. Browse to the Media Kit plugin and click on the deactivate link

**Expected Result:**
* The plugin should be deactivated without any error messages.
* Media Kit Page design will be broken.

----
### Delete the plugin

Delete the Publisher Media Kit plugin from the test site

**Test Steps**
1. Go to Plugins > Installed plugins
2. Browse down to the Publisher Media Kit plugin and click on the delete link
3. A popup should appear asking you to confirm that you want to delete the plugin. Click Ok.

**Expected Result:**
* A message should appear 'Publisher Media Kit plugin was successfully deleted.' 
* The plugin is no longer appearing in the list of installed plugins

----
## Media Kit Page

### Media Kit Page Creation
Verify that when plugin is activated,Media Kit Page should be created.

**Test Steps**
1. Login with test site.
2. Go to the Pages

**Expected Result:**
* Media Kit Page should be created and it will be appear in the page list

----
### Media Kit Page design
Media Kit Page should be match with visual design.

**Test Steps**
1. Go to the Media Kit Page
2. Open Figma design
3. Compare Media Kit Page design with figma design

**Expected Result:**
* Rendering and functionality should work as described.
* Design should match with figma
* All elements should be rendered with theme CSS

----
