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
Basically, we have a kind of utility class `PermissionsHandler` which is holding the logic of requesting and checking. If permission is granted it will go with normal flow and if permission is not granted it will request permission 

### PermissionsHandler 
