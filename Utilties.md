## ImagePickerHelper 

`ImagePickerHelper` class is used to maintain the functionality of picking image files either from camera or from gallery.

It has three functions:

#### openImagePicker()

This function opens the device's gallery and allows the user to select an image.

#### openCamera() 

This function opens the device's camera and allows the user to take a picture.

#### onActivityResult

This function is called after the user has selected or taken an image. It returns the `Uri` of the selected or taken image. It also calls the callback function that was passed in the constructor of the class.

`ImagePickerHelper` class also has a private function `getOutputMediaFileUri()` that is used to create a new file to store the taken image.

It uses the `FileProvider` class to generate a content URI for the file.

The class is used in the Metric app to allow the user to select or take an image.


## Android Permission 

This section will define about how we are requesting and getting permissions in Metric app.
Basically, we have a kind of utility class `PermissionHandler` which is holding the logic of requesting and checking. If permission is granted it will go with normal flow and if permission is not granted it will request permission 

### PermissionHandler 

`PermissionHandler` is an abstract class that provides a callback mechanism for handling the various outcomes of requesting permissions from the user.
It has four methods:

#### onPermissionGranted

This method is called when the user grants all the requested permissions. The developer should implement this method to handle the outcome when the user grants all the requested permissions

#### onPermissionDenied

This method is called when the user denies some or all of the requested permissions. The developer can implement this method to handle the outcome when the user denies some or all of the requested permissions. The default implementation of this method logs the denied permissions and displays a toast message "Permission Denied"

#### onPermissionNeverAskAgain

This method is called when the user has selected "Never ask again" for some or all of the requested permissions. The developer can implement this method to handle the outcome when the user has selected "Never ask again" for some or all of the requested permissions. The default implementation of this method logs the blocked permissions. It returns true.

#### onPermissionDeniedOnce

This method is called when the user denied permission once and will be asked again next time. The developer can implement this method to handle the outcome when the user denied permission once and will be asked again next time. The default implementation of this method logs the denied permissions and calls the `onPermissionDenied` method.

### PermissionsActivity

An activity that handles the requesting and handling of runtime permissions. It is used by the `PermissionsHandler` class to request permissions from the user and handle the result of the user's decision.
It retrieves the list of permissions to request from the intent and checks which of them are already granted. It then shows a rationale message to the user if specified and requests for the necessary permissions.

The activity also handles the result of the user's decision in the `onRequestPermissionsResult` method. If the user grants all the permissions, the `grant()` method is called. If the user denies any of the permissions, the `deny()` method is called. The `deny()` method also checks if the user has checked the "Don't ask again" option for any of the permissions, in which case it calls the `onPermissionNeverAskAgain()` method of the `PermissionHandler` class.

It also has `onPermissionDeniedOnce()` method which will be called once if user denied permission for first time. If user denied permission with "Don't ask again" option checked then `onPermissionNeverAskAgain()` will be called.

This activity is used by the `PermissionsHandler` class to request and handle runtime permissions, thus simplifying the process for the developer and providing a consistent user experience.


### PermissionsHandler

The `PermissionsHandler` object is a utility class that helps in requesting and handling permissions in an Android application. It is designed to simplify the process of requesting permissions, handling the results and providing a consistent way of handling denied or granted permissions. It allows the developer to request permissions and provide a rationale for why the permission is needed.

The object has methods, like `requestPermission()`, `disableLogging()`, `log()`, `requestPermission()` etc, that allows the developer to request permissions and handle the responses in a consistent way. It also has a nested class Options that allows the developer to customize the behavior of the `PermissionsHandler` object by setting options such as the text for the settings button, the title of the rationale dialog, and whether to send the user to settings when a permission is set to "Don't ask again".

The `PermissionsHandler` object uses the `PermissionsActivity` activity to handle the permission request and show the rationale if needed. The `PermissionsActivity` activity handles the permission request and shows a dialog for rationale if needed. It also handles the result of the permission request and notifies the `PermissionHandler` object of the result.