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
    "card_design": true,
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
- card_design - if true, then the "Card Design" tab appears in the component editing panel, in which you can get settings for using them in the ion-card component.

## Module files
The structure of any module looks like this:

![](https://github.com/nwicode/nwicode_api/raw/main/Screenshot_3.png)

form.php, icon.svg, inner.css, ionic.css, ionic.php, form.js, preview.php, preview_js.php - these files are needed only for components and modules used in the constructor. 

**Additionally, the folder may contain the file default_value.php.** This file contains the data that is placed in the table when the component is placed on the form.
```php
<?php

    /**
     * Default values for module
     * used for fill component data filed after drop to pagcard
     */

     $default_values['code']['font_size'] = "15";
     $default_values['code']['text_align'] = "center";
     $default_values['code']['background_color'] = "--ion-color-primary";
     $default_values['code']['text_color'] = "--ion-color-light";
     $default_values['code']['left_button_color'] = "--ion-color-primary";
     $default_values['code']['left_button_color_value'] = "f4f5f8";
     $default_values['code']['left_button_text_color'] = "--ion-color-light";
     $default_values['code']['left_button_text_color_value'] = "#f4f5f8";
     $default_values['code']['left_button_icon'] = "add-outline";
     $default_values['code']['left_button_icon_color'] = "--ion-color-light";
     $default_values['code']['left_button_icon_color_value'] = "#f4f5f8";
     $default_values['code']['left_button_action'] = "-";
     $default_values['code']['left_button_type'] = "solid";
     $default_values['code']['left_button_border_radius'] = "5";
     $default_values['code']['TRANSLATIONS']['ru']['FOOTER_LB_TITLE'] = "Click";
     $default_values['code']['TRANSLATIONS']['en']['FOOTER_LB_TITLE'] = "Click";

     //element height and width(for calcualte positions)
     $default_values['width']=100;
     $default_values['height']=36;

?>
```

"app" - this directory is copied entirely into the ionic project. All files that are in this directory will be copied to the project and can be connected to it. Including the assets directory.

"preview" - this directory is copied entirely into the preview folder. All files that are in this directory will be copied to the preview folder and can be connected to preview controller. Preview does not support Angular2 and older, but does support AngularJS. If any files in this folder have a .js extension, those files will be automatically linked to the index file in the preview and also automatically linked to the main controller:

![](https://github.com/nwicode/nwicode_api/raw/main/Screenshot_8.png)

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
### Tabs in form

If the component contains a lot of settings, it will be correct to use the division into tabs. In this case, an accordion type dropdown will be created for each tab. Each tab has contatin filled "name" attribute - name wil be show in accordion title. You can view example in list_row component.
```html
<form-tab name="Item settings">
... form html.
</form-tab>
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

### Card design
If this option is enabled in the package.json, then a separate tab appears in the component settings to configure the element of the ion-card type, which will serve as a wrapper. The developer himself must make the necessary settings for the module and add the ion-card to his module.

It should be noted that there is transparency in the module settings, so to use it instead of the color attribute, you need to calculate the HEX value of the color and add an alpha channel to it, and then use the resulting value in the "style" --background.
```php
<?php if ($component_data['component']['use_card']==1) { ?>
		<ion-card style="
		border-style: solid; 
		padding: <?php echo $component_data['component']['card_padding_top']?>px  <?php echo $component_data['component']['card_padding_left']?>px; 
		left: <?php echo $component_data['component']['x0']?>px; top: <?php echo $component_data['component']['y0']?>px; 
		height: <?php echo $component_data['component']['height']?>px; width: <?php echo $component_data['component']['width']?>px;  
		--background: <?php echo $card_background_color_value?><?php echo dechex(255/100*$component_data['component']['card_opacity'])?>; 
		border-color: <?php echo $card_border_color_value?>; 
		border-width: <?php echo $component_data['component']['card_border_width'];?>px; 
		border-radius: <?php echo $component_data['component']['card_border_radius'];?>px;
		-webkit-box-shadow: <?php echo $component_data['component']['card_shadow'];?>;
		box-shadow: <?php echo $component_data['component']['card_shadow'];?>;
		
		" id="simple_text_<?php echo $component_data['page_component_id']?>" class="component-resizeble-hv component-draggable component_inner_wrapper <?php echo $component_data['component']['css_class']?>" <?php if (isset($component_data['page_component_id'])) {?>component-id="<?php echo $component_data['page_component_id']?>"<?php } ?>>
		<?php echo $text ;?>
		</ion-card>
<?php }else {?>
	<div 
	style="left: <?php echo $component_data['component']['x0']?>px; top: <?php echo $component_data['component']['y0']?>px; height: <?php echo $component_data['component']['height']?>px; width: <?php echo $component_data['component']['width']?>px; " 
	id="simple_text_<?php echo $component_data['page_component_id']?>" class="component-resizeble-hv component-draggable component_inner_wrapper <?php echo $component_data['component']['css_class']?>" <?php if (isset($component_data['page_component_id'])) {?>component-id="<?php echo $component_data['page_component_id']?>"<?php } ?>>
		<?php echo $text ;?>
	</div>
<?php }?>
```

### inner.css and inner.php
These files are used to display the component in the page preview in the page list.

![](https://github.com/nwicode/nwicode_api/blob/main/Screenshot_6.png?raw=true)

The global variable $component_data is available in the inner.php file, just like in the form.php file.

You can use the IONIK framework syntax in the file, but it should be noted that SCSS variables will not work, therefore, for the correct display of elements, it is necessary to assign them forcibly through the "style" attribute.

The element must be wrapped in a custom div with an attribute containing "page_component_id" and use class "component-selectable":
```php
<div 
style="left: <?php echo $component_data['component']['x0']?>px; top: <?php echo $component_data['component']['y0']?>px; height: <?php echo $component_data['component']['height']?>px; width: <?php echo $component_data['component']['width']?>px;"
class="component-resizeble component-draggable component_inner_wrapper"
id="page_element_0315" class="component-selectable" <?php if (isset($component_data['page_component_id'])) {?>component-id="<?php echo $component_data['page_component_id']?>"<?php } ?>>
...
</div>
```
When displaying a list of screens, a handler is attached to each block with this class, which will open the form of the component on click.
The component must be wrapped in a block with a class **component_inner_wrapper**.

Addtionaly, if needet, add to wrapper these classes:
1. **component-resizeble** - if component resizeble by X
3. **component-resizeble-hv** - if component resizeble by X and Y
3. **component-draggable** - if component draggable


### ionic.css and ionic.php

These files are used when creating the application.

The content from ionic.css is placed in the page_<page_id>.page.scss file of the page that uses this component. This file is allowed to use SCSS syntax.

The global variable $component_data is available in the ionic.php file, just like in the form.php and inner.php file. 
The generated content from ionic.php is placed in the page_<page_id>.page.html file of the page that uses this component.

### preview.php

This file use in preview mode. Preview mode doesn't support Angualar>=2 code, but full supporting IONIC UI html and AngularJS framework. 
The global variable $component_data is available in the preview.php file, just like in the form.php and inner.php file. 
If this file does not exist, then inner.php will be shown instead. But we recommend making a separate preview file of the component. It is very easy to adapt from ionic.php - usually it is enough just to replace Angular directives with their counterparts in AngularJS

### preview_js.php

This file is used only for previews. All the same variables are available in it as in inner.php and in ionic.php and in preview.php.
Everything that is output in this file will be output inside the main controller:
![](https://github.com/nwicode/nwicode_api/raw/main/Screenshot_9.png)

### INSTALLS folder
This folder mb contais TWO files:
1. install.php
2. component_data.php

**install.php** - This is not a required file. Contains a PHP class with predefined methods that are run at a specific moment in the application build. The class name must match the class name in pakage.json. The current model App\Models\ApplicationPageComponent is passed to the class methods.

```php
<?php

use Illuminate\Database\Eloquent\Factories\HasFactory;
use Illuminate\Database\Eloquent\Model;
use App\Models\Application;
use App\Models\Application_Languages;
use App\Models\Application_IAP;
use App\Models\Application_Page;


class CrashlyticsInstall
{
    use HasFactory;
	
	//run after creating app.modulete.ts and app.component.ts
	public function afterAppModuleCreate(Application $app) {
		echo "afterAppModuleCreate fired on " . $app->name ."\n";
	}
	
	//run after copy /app folder to project
	public function afterCopyComponentSources(Application $app) {
		echo "afterCopySources fired on " . $app->name ."\n";
	}
	
	//run after add dependencies and devdependencies to package.json
	public function afterAddDependencies(Application $app) {
		echo "afterAddDependencies fired on " . $app->name ."\n";
	}
	
	//run after create google json file and plist.info file
	public function afterSaveFirebaseFiles(Application $app) {
		echo "afterSaveFirebaseFilesfired on " . $app->name ."\n";
	}
	
	//run after npm install
	public function afterInstallNpmDependencies(Application $app) {
		echo "afterInstallNpmDependencieson " . $app->name ."\n";
	}


}
```
Using these methods, you can perform the necessary manipulations with the source. For example, to replace some value in a file:
```php
<?php

use Illuminate\Database\Eloquent\Factories\HasFactory;
use Illuminate\Database\Eloquent\Model;
use App\Models\Application;
use App\Models\Application_Languages;
use App\Models\Application_IAP;
use App\Models\Application_Page;


class OneSignalInstall
{
    use HasFactory;
	
	//change one signal ID in app.module
	public function afterAppModuleCreate(Application $app) {
		$app_dir_template = public_path() . '/storage/application/' . $app->id . '-'.$app->unique_string_id.'/sources/src/app/';
		$content = file_get_contents($app_dir_template.'app.component.ts');
		$content = str_replace("{{ONE_SIGNAL_API}}",$app->one_signal_id,$content);
		$content = file_put_contents($app_dir_template.'app.component.ts', $content);
		
	}
	

	
}

```

**component_data.php** - This file contains a mechanism for connecting custom services, functions, methods to the application source. This file has a predefined structure.
Example:
```php
<?php

/**
	The array returns data that is inserted into the page code on the device.
*/

$component_data = [];

//app.module data
$component_data['app.module.ts'] = [
	"import" => ["import { NgModule} from '@angular/core';","import { BrowserModule } from '@angular/platform-browser';", "import { RouteReuseStrategy } from '@angular/router';","import { IonicModule, IonicRouteStrategy } from '@ionic/angular';","import { AppComponent } from './app.component';","import { AppRoutingModule } from './app-routing.module'; ", "import { TranslateModule, TranslateLoader } from '@ngx-translate/core';", "import {FormsModule, ReactiveFormsModule} from '@angular/forms';"],
	"declarations" => "AppComponent",
	"entryComponents" => "",
	"imports" => ["BrowserModule","IonicModule.forRoot()","AppRoutingModule","TranslateModule.forRoot()", "FormsModule", "ReactiveFormsModule"],
	"providers" => "{ provide: RouteReuseStrategy, useClass: IonicRouteStrategy }",
	"bootstrap" => "AppComponent",
];

//app.component data
$component_data['app.component.ts'] = [
	"import" => ["import { Component } from '@angular/core';","import { Capacitor } from '@capacitor/core';"],
	"variables" => "",
	"constructor_objects" => "",
	"constructor" => "",
	"ngOnInit" => "",
	"ngOnDestroy" => "",
	"ionViewWillEnter" => "",
	"ionViewDidEnter" => "",
	"ionViewWillLeave" => "",
	"ionViewDidLeave" => "",
	"body" => '',
];


//app.component data
$component_data['app.routing-module.ts'] = [
	"{ path: 'network-error', loadChildren: () => import('./network-error/network-error.module').then( m => m.NetworkErrorPageModule)}",
	"{ path: 'application-blocked', loadChildren: () => import('./application-blocked/application-blocked.module').then( m => m.ApplicationBlockedPageModule)}",
	"{ path: 'start', loadChildren: () => import('./start/start.module').then( m => m.StartPageModule)}",
    "{ path: 'login', loadChildren: () => import('./login/login.module').then( m => m.LoginModule)}",
    "{ path: 'register', loadChildren: () => import('./register/register.module').then( m => m.RegisterModule)}",
	"{path: '', redirectTo: 'start', pathMatch: 'full'}",
];


//wil be added to all pages
$component_data['*.routing-module.ts'] = [];

//wil be added to all pages
$component_data['*.module.ts'] = [
	"import" => ["import { CommonComponent} from '../CommonComponent';"],
	"declarations" => "",
	"entryComponents" => "",
	"imports" => ["CommonComponent"],
	"providers" => "",
	"bootstrap" => "",
];

//wil be added to all pages
$component_data['*.component.ts'] = [
	"import" => ["import {TranslationService} from './../_services/system/translation.service';", "import {NavigateService} from './../_services/system/navigate.service';", "import {SystemSettingsService} from './../_services/system/system-settings.service';"],
	"variables" => "",
	"constructor_objects" => ["public translationService: TranslationService","public navigateService: NavigateService","public systemSettingsService: SystemSettingsService"],
	"constructor" => "",
	"ngOnInit" => "",
	"ngOnDestroy" => "",
	"ionViewWillEnter" => "",
	"ionViewDidEnter" => "",
	"ionViewWillLeave" => "",
	"ionViewDidLeave" => "",
	"body" => '',
];

?>
```

How is the process of connecting modules to the application:
```php
//app.module data
$component_data['app.module.ts'] = [
	"import" => ["import { GlobalErrorHandlerService } from './_services/crashlytics';","import { ErrorHandler } from '@angular/core';"],
,
	"declarations" => "",
	"entryComponents" => "",
	"imports" => "",
	"imports_after" => "",
	"providers" => "",
	"bootstrap" => "",
];
```
This entry modifies the app.module.ts file - 
![https://github.com/nwicode/nwicode_api/blob/main/Screenshot_7.png](https://github.com/nwicode/nwicode_api/blob/main/Screenshot_7.png)

Similarly, there is a connection to the app.component.ts. Matching entries by key from the array are placed in a specific section in the file.
```php
$component_data['app.module.ts'] - adds his entries in app.module.ts
$component_data['app.component.ts'] - adds his entries in app.component.ts
$component_data['*.component.ts'] - adds his entries in all *.page.ts
$component_data['*.module.ts'] - adds his entries in all *.module.ts
$component_data['app.routing-module.ts'] - adds his entries in app.routing-module.ts
$component_data['*.routing-module.ts'] - adds his entries to all *.routing-module.ts
```

You can easily add your routes to any page of the application, or add it globally for everyone:
```php
$component_data['app.routing-module.ts'] = [
	"{ path: 'network-error', loadChildren: () => import('./network-error/network-error.module').then( m => m.NetworkErrorPageModule)}",
	"{ path: 'application-blocked', loadChildren: () => import('./application-blocked/application-blocked.module').then( m => m.ApplicationBlockedPageModule)}",
	"{ path: 'start', loadChildren: () => import('./start/start.module').then( m => m.StartPageModule)}",
    "{ path: 'login', loadChildren: () => import('./login/login.module').then( m => m.LoginModule)}",
    "{ path: 'register', loadChildren: () => import('./register/register.module').then( m => m.RegisterModule)}",
	"{path: '', redirectTo: 'start', pathMatch: 'full'}",
];
```
What are the keys in the array:
```php
$component_data['*.component.ts'] = [
	"import" => "",
	"variables" => "",
	"constructor_objects" => "",
	"constructor" => "",
	"ngOnInit" => "",
	"ngOnDestroy" => "",
	"ionViewWillEnter" => "",
	"ionViewDidEnter" => "",
	"ionViewWillLeave" => "",
	"ionViewDidLeave" => "",
	"body" => '',
];
```
* **import **- values from here are added to the beginning of component.ts or page.ts right after the import section
* **variables **- Variables are assigned, for example public may_value:ant = "here is my value";
* **constructor_objects **- some like ["private myService:MyService","public myPublicService: MyPublicService"]
* **constructor **- Here you can add any code that runs inside the constructor method - constructor() { ...This code will be inserted here... }
* **ngOnInit **-  Here you can add any code that runs inside the ngOnInit method - ngOnInit() { ...This code will be inserted here... }
* **ngOnDestroy **-  Here you can add any code that runs inside the ngOnDestroy method - ngOnDestroy() { ...This code will be inserted here... }
* **ionViewWillEnter **-  Here you can add any code that runs inside the ionViewWillEnter method - ionViewWillEnter() { ...This code will be inserted here... }
* **ionViewDidEnter **-  Here you can add any code that runs inside the ionViewDidEnter method - ionViewDidEnter() { ...This code will be inserted here... }
* **ionViewWillLeave **-  Here you can add any code that runs inside the ionViewWillLeave method - ionViewWillLeave() { ...This code will be inserted here... }
* **ionViewDidLeave **-  Here you can add any code that runs inside the ionViewDidLeave method - ionViewDidLeave() { ...This code will be inserted here... }
* **body **- You can add your own method here, it will be available for use on the page.

### **app** folder
everything in this folder will be copied to /sources/app. Thus, if your module contains some files that need to be included and used in the application, then put them here, and include them using component_data.php

## Examples

You can find some modules here [https://github.com/nwicode/nwicode_api/tree/main/examples/components](https://github.com/nwicode/nwicode_api/tree/main/examples/components)