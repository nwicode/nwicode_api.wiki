# Modules and components
Components and modules are of two types: system and visual. System modules placed in storage\components\modules\system path. Visual components (buttons, charts, lists etc) placed in storage\components\modules\visual

## Module structure
Each module contains its own description in the file "package.json":
```sh
{
    "name": "OneSignal PUSH",
    "class": "OneSignalInstall",
    "code": "02_onesignal_nwicode",
    "type": "system",
    "category": "modules",
    "position": "footer",
    "description": "OneSignal PUSH module",
    "author": "NWICODE Team",
    "email": "support@nwicode.com",
    "version": "1.0.0",
    "release": "11.12.2021",
    "component": false,
    "free_to_distribute": true,
    "run_command": [
      "npm install @capacitor-community/firebase-crashlytics"  
    ],
    "dependencies": [
      "\"@ionic-native/onesignal\": \"^5.31.1\"",
      "\"onesignal-cordova-plugin\": \"^3.0.1\""
    ],
	"devDependencies": []
 }
```
- name - Module name
- class - name of PHP class. This class is used to make and modify the sources during the installation and build process of the application.
- code  - Unique code of the module in the system. Unique value.
- type - system or visual. Module type. System modules - system, visual modules (which are used in the constructor) - visual.
- category - Module category. The category is used to distribute visual components in the constructor. Category in constructor created automaticaly.
- version - Module version
- release - Module last release date
- run_command - These commands will be executed in the shell before building the application. Commands can deliver additional packets, write variable values, or perform other manipulations.
- dependecies and devDependencies - Additional dependencies used by the module, which must be specified in package.json file.

## Module files
The structure of any module looks like this:

![](https://github.com/nwicode/nwicode_api/blob/main/Screenshot_3.png)

form.php, icon.svg, inner.css, ionic.css, ionic.php, form.js - these files are needed only for components and modules used in the constructor.

"app" - this directory is copied entirely into the ionic project. All files that are in this directory will be copied to the project and can be connected to it. Including the assets directory.

"installs" - contains files for connecting files from the "app" folder to the project. This folder contains two files - installs.php

### form.php
This is the form that is shown in the component's settings on the canvas.
![](https://github.com/nwicode/nwicode_api/raw/main/Screenshot_4.png)

The global variable component_data is available in this file. This is an associative array containing component parameters and data about the application and the current page.
Fields present in component_data:

```sh
$component_data['app_id'] - current application id
$component_data['page_id'] - current page id (The page on which the component is used).
$component_data['page_component_id'] - Component ID from application_page_components table (model App\Models\ApplicationPageComponent)
$component_data['page_component_code'] - Component CODE from application_page_components table (model App\Models\ApplicationPageComponent)
$component_data['application'] - current model App\Models\Application
$component_data['page'] - current model App\Models\Application_Page
$component_data['colors'] - colors, used in current application (this method from App\Models\Application)

also $component_data contains all data from package.json
```
Each component has its own data. This data is stored in the application_page_components ((model App\Models\ApplicationPageComponent) table in the "code" field in JSON format.Before the form is shown, this data is also added to the $component_date variable.

When the user clicks on the Save form, the handler collects data from all form fields, serializes it, and places it in the "code" field in the application_page_components table (model App\Models\ApplicationPageComponent) for the current component.

**When the form of the component is opened, you must programmatically fill in all the fields used.Automatic filling of fields is not provided.**

### Using the built-in dialogs for selecting icons, colors, text
When the form is loaded, all buttons are checked for the following attributes:
1. icon-dialog
2. color-dialog
3. string-dialog
4. texts-dialog

For example
```js
<button id="title-button" string-dialog string-values='<?php echo json_encode($rbtitle_langs)?>' class="btn btn-icon btn-warning btn-xs mr-2"><i class="fas fa-pen"></i></button>
```
Click on this button opened dialog for multilangual string and pass to this dialog values from 'string-values' attribute.
After dialog closed, will be called event from form.js file.

### How multilingual data is stored
The form only works with string values. If you need to store multilingual values in the component, the field should look something like this:
```sh
<input type="hidden" name="TRANSLATIONS[en][FOOTER_TITLE]" value="some text value"  />
<input type="hidden" name="TRANSLATIONS[en][FOOTER_BUTTON_TITLE]" value="some text value"  />
<input type="hidden" name="TRANSLATIONS[en][FOOTER_RIGHT_BUTTON_TITLE]" value="some text value"  />
```
In this case, if the field name is [TRANSLATION][EN][PHRASE_KEY] before saving in the "code" field in the application_page_components table (model App\Models\ApplicationPageComponent) to will be converted to a structure:
```php
$code['TRANSLATION'] => [
 [en]=> 
   [
     "FOOTER_TITLE" => "some text value",
     "FOOTER_BUTTON_TITLE" => "some text value",
     "FOOTER_RIGHT_BUTTON_TITLE" => "some text value",
   ]     
]
```
### Use javascript handlers and JQUERY
You can add any onclick events to buttons and process them in the form.js file. You can add any on-click events to buttons, and process them in the form.js file. Events must be added with the classic "vanilla" method, but jQuery syntax can be used inside the method.
```js
<button id="rb-icon-clear" onclick="clearrightIcon()" class="btn btn-icon btn-danger btn-xs mr-2"><i class="fas fa-times"></i></button>
```
form.js:
```js
function clearLeftIcon() {
	$("#left_button_icon").val("");
	$("#left_button_icon_2").attr("name","-");
	event.preventDefault();
	return false;
}
```

### form.js
When the component form is loaded, form.js is also loaded. This file contains several functions that are called when the following events occur:
1. function component_init_form(form_data,component_data,page_data)
```js
function component_init_form(form_data,component_data,page_data) {
	console.log("default_footer component_init_form fired!");
	console.log("form_data:");
	console.log(form_data);
	console.log("component_data:");
	console.log(component_data);
	console.log("page_data:");
	console.log(page_data);
	
	//set font size indicator
	$(".font_range_value").html(form_data.font_size);

}

```
All form fields, all component fields, and all page fields are passed to the function. This may be needed during the initial drawing of the form and the initial filling of the required fields. This function is requered.

2. function component_data_changed(form_data,component_data,page_data) {
```js
function component_data_changed(form_data,component_data,page_data) {
	console.log("default_footer component_data_changed fired!");
	console.log("form_data:");
	console.log(form_data);
	console.log("component_data:");
	console.log(component_data);
	console.log("page_data:");
	console.log(page_data);

	//set font size indicator
	$(".font_range_value").html(form_data.font_size);

	//checkboxex
	if ($("input[name='use_left_button']").is(':checked')) $("input[name='use_left_button']").val(1); else $("input[name='use_left_button']").val(0);

}

```
This function run after every form fields change. This may be needed when displaying some values that depend on the form. All current form fields, all component fields, and all page fields are passed to the function.  This function is requered.

3. function color_selected(button, color_result)
```js
function color_selected(button, color_result) {

	if (!jQuery.isEmptyObject(color_result)) {
		console.log("default_footer color_selected fired!");
		console.log("button");
		console.log(button);
		console.log("color_result");
		console.log(color_result);
		
		//if background-color-button clicked
		if (button.id=="background-color-button") {
			$("#background-color-block .color-block").css('background-color', color_result.color_value);
			$("#background-color-block input[name='background_color']").val(color_result.color_name);
		}		

	}
}

```
This is a mandatory feature. After closing the dialog with colors, the HTMLElement of the button and the result of the dialog are passed to this function. By examining the parameters of the HTMLElement button, you can determine which button was pressed and perform the necessary actions.

4. function icon_selected(button, icon_result)
```js
function icon_selected(button, icon_result) {
	
		if (!jQuery.isEmptyObject(icon_result)) {
		console.log("default_footer icon_selected fired!");
		console.log("button");
		console.log(button);
		console.log("icon_result");
		console.log(icon_result);

		if (button.id=="lb-icon-button") {
			$("#left_button_icon").val(icon_result);
			$("#left_button_icon_2").attr("name",icon_result);
		}

		if (button.id=="rb-icon-button") {
			$("#right_button_icon").val(icon_result);
			$("#right_button_icon_2").attr("name",icon_result);
		}
	}
}
```
This is a mandatory feature. After closing the dialog with icons, the HTMLElement of the button and the result of the dialog are passed to this function. By examining the parameters of the HTMLElement button, you can determine which button was pressed and perform the necessary actions.

5. function strings_inputted(button, result)
```js
function strings_inputted(button, result) {

	if (!jQuery.isEmptyObject(result)) {
		console.log("default_footer texts_inputted fired!");
		console.log("button");
		console.log(button);
		console.log("result");
		console.log(result);

		if (button.id=="title-button") {
			for (let lng in result) { 
				$("input[name='TRANSLATIONS["+lng+"][FOOTER_TITLE]']").val(result[lng]);
				$("#TRANSLATIONS_"+lng+"_FOOTER_TITLE").html(result[lng]);
				$("#title-button").attr("string-values",JSON.stringify(result));	//redefine default values with new
			};
		}

	}
}
```
This is a mandatory feature. After closing the dialog with multilangual string, the HTMLElement of the button and the result of the dialog are passed to this function. By examining the parameters of the HTMLElement button, you can determine which button was pressed and perform the necessary actions.

### icon.svg
Icon displayed in components gallery.

![](https://github.com/nwicode/nwicode_api/blob/main/Screenshot_5.png)


### inner.css and inner.php
These files are used to display the component in the page preview in the page list.

![](https://github.com/nwicode/nwicode_api/blob/main/Screenshot_6.png?raw=true)

The global variable $component_data is available in the inner.php file, just like in the form.php file.

You can use the IONIK framework syntax in the file, but it should be noted that SCSS variables will not work, therefore, for the correct display of elements, it is necessary to assign them forcibly through the "style" attribute.

The element must be wrapped in a custom div with an attribute containing "page_component_id" and use class "component-selectable":
```php
<div id="page_footer_0315" class="component-selectable" <?php if (isset($component_data['page_component_id'])) {?>component-id="<?php echo $component_data['page_component_id']?>"<?php } ?>>
...
</div>
```
When displaying a list of screens, a handler is attached to each block with this class, which will open the form of the component on click.


### ionic.css and ionic.php

These files are used when creating the application.

The content from ionic.css is placed in the page_<page_id>.page.scss file of the page that uses this component. This file is allowed to use SCSS syntax.

The global variable $component_data is available in the ionic.php file, just like in the form.php and inner.php file. 
The generated content from ionic.php is placed in the page_<page_id>.page.html file of the page that uses this component.
