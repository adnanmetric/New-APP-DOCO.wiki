This page will define the use of extension class in our app

## ContextExtension
This is an extension class for the Android Kotlin programming language. It contains following 
functions: `isNetworkAvailable()`, `transactionsAdapterCallBac()`, `showDialog()`, `setUpFilterDialog()`, `startNewActivityFinish()`, `startNewActivity()`, 
`openBrowser()`, `openWhatsApp()`, `sendImageDownloadedNotification()`, `dismissKeyboard()`, `generateNotificationFreeTrial()`, `showSuccessAnim()`, and 
`addLottie()`. 

#### isNetworkAvailable
`isNetworkAvailable()` is a function that extends the Context class and is used to check if the device has an active internet connection. It does this by getting the system service for connectivity and checking the `activeNetworkInfo` property. If it is not null and is connected, it returns true, otherwise it returns false.

#### transactionsAdapterCallBac

`transactionsAdapterCallBac()` is a function that extends the `BaseFragmentMain` class and takes an optional parameter `callBack` of type `((dataModel: DataModel, key: String) -> Unit)`. It returns an object of type `CallBackItemViewAllData`, which is an interface that contains three methods:

`markAsPaid(key: String, model: DataModel)`: This method takes in a key and model and displays a dialog box to mark it as paid.<br/>
`showDocument(url: String)`: This method takes in a `url` and shows a dialog box to display the document.<br/>
`onNodeClick(dataModel: DataModel, key: String)`: This method takes in a `dataModel` and key and navigates to different fragments based on the type of `dataModel`.<br/>

The `transactionsAdapterCallBac()` function is used to handle callbacks from an adapter used to display transactions in the app. Depending on the type of transaction, it navigates to different fragments and passes along the appropriate data in a bundle. If a callback is provided as a parameter, it is invoked with the `dataModel` and key as arguments.

#### showDialog
This is a function that extends the `BaseFragmentMain` class and takes two parameters: `imgUrl` and `imgUri`. The function creates a Dialog object and sets its layout to `custom_layout` which is defined in the layout folder. 

Then the function checks if `imgUri` is not null, if it is not it assigns the value of `imgUri` to uri else it assigns the value of imgUrl to uri. Then it uses the Picasso library to load the image from the url or uri into the ImageView and set some placeholder and error image.

The function then shows the dialog by calling dialog.show(). It is used to display an image in a dialog box, and it can take either a URL or a Uri as an input. The image is loaded using the Picasso library, which handles loading and caching the image for efficient memory usage.

#### setUpFilterDialog

This method sets up a filter dialog using a `BottomSheetDialog`. The layout for the dialog is inflated using R.layout.dialog_filter and the dialog is given a transparent background. The dialog is also set to be non-cancelable, so it cannot be dismissed by clicking outside of it.

It sets up a dropdown list for transaction type, and depending on the user's plan type, it will show different options in the list. If the user's plan type is 'Free', it will show a limited set of options, otherwise it will show all options.
It also sets up a listener for when the user selects a date range and sets the `filteredDate` variable accordingly.
sets up a listener for `expenseTypeInput` and when a certain transaction type is selected it will show or hide `expenseTypeInput`.
It also sets up an adapter for the `etTransactionType`, `etSelectDate`, and `expenseTypeInput` dropdown list.

This method should be called to set up the filter dialog and its associated elements in the fragment.

#### startNewActivityFinish

This method is used to start a new activity and finish the current activity. It takes in one parameter, a class , which represents the class of the new activity to be started. The method creates a new intent with the current activity as the context and the class of the new activity passed in as the target. It then starts the new activity using this intent and finishes the current activity.

#### startNewActivity

This method creates a new intent with the current activity as the context and the class of the new activity passed in as the target. It then starts the new activity using this intent.

#### openBrowser

This method is used to open a website in the device's default browser. It takes in one parameter, a `url` of type `String`, which represents the URL of the website to be opened. The method creates a new intent with action set to `Intent.ACTION_VIEW` and the `url` passed in as the data. It then starts the activity using this intent, which opens the website in the device's default browser

#### openWhatsApp

This method is used to open WhatsApp and start a chat with a specific number. It takes in one parameter, a number of type String, which represents the phone number to start a chat with. The method creates a URL with the phone number passed in, then creates a new intent with action set to `Intent.ACTION_VIEW` and the URL as the data. It then starts the activity using this intent, which opens WhatsApp and starts a chat with the specified number. The method also handle any exception that might occur while opening WhatsApp.

#### sendImageDownloadedNotification

This method is used to send a notification to the user after an image has been downloaded. It takes in two parameters:<br/>

* `fileName of type String`, which represents the name of the downloaded image.
* `chooser of type Intent`, which represents the intent to be used when the user taps on the notification.<br/><br/>

The method creates a `PendingIntent` using the chooser intent and sets it as the content intent of the notification. It also sets the title, text and icon of the notification. It also checks the android version and sets the notification icon and color accordingly. It also creates a notification channel if the android version is Oreo or above. It also saves the notification in the `viewModel`.


#### dismissKeyboard

This method is used to dismiss the keyboard. It gets an instance of the `InputMethodManager` and gets the window token of the current focus. If the window token is not null, it uses the `InputMethodManager` instance to hide the keyboard.

#### generateNotificationFreeTrial

This method is used to generate a notification for free trial. it takes in three parameters:

* `title of type String`, which represents the title of the notification.
* `message of type String`, which represents the message of the notification.
* `key of type String`, which is an optional parameter, it is not used in the method. <br/>

The method creates a `PendingIntent` using the `NavDeepLinkBuilder` class, which takes the context, the target activity, the navigation graph and the destination as parameters. It then sets the title, text, and icon of the notification. It also sets the notification color and priority. It also creates a notification channel if the android version is Oreo or above.

#### showSuccessAnim

This method is used to show a success animation. it takes no parameters. It uses the `visible()` method to make the view (`lottiAnimation`) visible, and the `playAnimation()` method to start the animation. It is important to note that this method is intended to be used in `MainActivity` because it refers to a binding variable binding which is only available in `MainActivity`.


#### addLottie

This method is used to add an animator listener to a Lottie animation view. The method attaches an anonymous class implementing the `Animator.AnimatorListener` interface, to the Lottie animation view. The listener overrides the `onAnimationEnd` method and sets the animation view to be invisible and paused when the animation ends.
It's important to note that this method assumes that the view `lottiAnimation` is a `LottieAnimationView` and that the binding variable is a variable used to bind the layout of the `MainActivity`.

## Extension 

This is a collection of extension functions for various classes such as `Toolbar`, `TextInputEditText`, `MaterialButton`, `EditText`, and `TextInputLayout`. These functions add additional functionality to the classes they extend.

#### setTitle1

This function is for `Toolbar`, This function sets the title of the Toolbar with the given label and textView. It also takes in arguments bundle, it uses data pattern with the args to build a valid URI, if the argument is not found the function will return

#### onTextChange

This function is for `TextInputEditText`: This function adds a `TextWatcher` to the `TextInputEditText` and calls the given function with the text of the view as the parameter whenever the text changes.

#### showDatePicker

This function is for `MaterialButton`: This function sets an `onClickListener` on the `MaterialButton` and it opens a `MaterialDatePicker` when clicked.

#### onTextChange 

This method is for `EditText`: This function adds a `TextWatcher` to the `EditText` and calls the given function with the text of the view as the parameter whenever the text changes. It can be used as an infix function.

#### onTextChange 

This method is for `TextView`: This function adds a `TextWatcher` to the `TextView` and calls the given function with the text of the view as the parameter whenever the text changes.

#### afterTextChange for EditText

This function adds a `TextWatcher` to the `EditText` and calls the given function with the Editable of the view as the parameter after text changes.

#### setErrorr

his function sets the error message on the `TextInputLayout` only if the text inside the `EditText` is empty and it returns true if the text is empty otherwise it returns false.

#### constraintsBuilder

`constraintsBuilder` is a variable that creates the calendar constraints for the `MaterialDatePicker` and it sets the constraints to only allow dates going backwards from the current date.

This code is a part of an Android application, which you mentioned as "Metric" an accounting app. These functions might be used to add functionality to the views in the app, specifically for managing and viewing expenses, incomes, withdraws and deposits.


## ReportsExtension

It is used to generate a PDF report for "Metric" app.

#### busnessName

`usnessName` which takes the business name of the user, replaces spaces with underscores, and converts it to uppercase. If the user's business name is not found, it defaults to "Metric_app_null".

#### pdfForGrowing for AddRevenueFragment

The `pdfForGrowing` function extends `AddRevenueFragment` it starts by accessing the `revenueViewModel` object and applies the following logic:

* It creates a string variable `dateTimeStr` which stores the date of the income in string format.
* A variable `businessReportId` which is a combination of the business name and the string "IN_" and the date of the income.
* It then clears the `listReport` list and adds several `ReportModel` objects containing information about the income report such as the type of report, the income ID, the business report ID, the date of the income, the number of orders received, the number of repeat customers, the income from the orders, and various expense related information such as direct expense, material charges, transport/delivery charges, commission charges, and other charges.
* It includes information about whether the amount has been paid, the time it was created, and what the income was for.
* It also takes an image file if provided and generates a report with the given name and image. <br/>

This function generates a PDF report for revenue in the "Metric" app, which includes various information about the income report and expense related information. The function is called on `AddRevenueFragment` class and it takes the help of `revenueViewModel` and `incomeDataModel` to get the data and also it takes image as a parameter which is optional.

#### pdfForGrowing for AddExpenseFragment

This function is used to generate PDF reports for expenses it extends the `AddExpenseFragment`, The `pdfForGrowing` function for the `AddExpenseFragment` class starts by creating a variable `dateTimeStr` which stores the date of the expense in string format. A variable `businessReportId` is created which is a combination of the business name and the string "IN_" and the date of the expense. It takes an image file if provided and generates a report with the given name and image.

#### pdfForGrowing for AddWDDepositFragment

This function for the `AddWDDepositFragment` class starts by creating a variable `dateTimeStr` which stores the date of the deposit in string format. A variable `businessReportId` is created which is a combination of the business name and the string "IN_" and the date of the deposit. It takes an image file if provided and generates a report with the given name and image.


In summary, these functions generate PDF reports for expenses, revenues, and deposits in the "Metric" app, which includes information such as the expense/revenue/deposit ID, the business report ID, the date of the expense/revenue/deposit, the amount, the type of expense/revenue/deposit, whether the amount has been paid, the time it was created, and the purpose of the expense/revenue/deposit. The function is called on `AddExpenseFragment`, `AddRevenueFragment`, and `AddWDDepositFragment` classes and it takes the help of `expenseViewModel`, `revenueViewModel`, `wdViewModel` to get the data and also it takes image as a parameter which is optional.


#### sendEmailWithPdf

An extension function for the `BaseFragmentMain` class, which is used to send an email with a PDF attachment in the "Metric" app. The function takes two parameters, a `dataModel` object, and a string `str`.

The function first checks if the user's plan type is "growing" by checking the value of `planType` against the constant `Constants.PLAN_TYPE_GROWING`. If the user's plan type is "growing", the function proceeds to check the value of `dataModel.type`. Depending on the value of `dataModel.type`, the function calls one of the following functions:

* If `dataModel.type` is `Constants.WITHDRAWAL_COLLECTION`, the function calls `deleteWithdrawal` and passes in the `dataModel` object and the string str + "_WD_".
* If `dataModel.type` is `Constants.EXPENSE_COLLECTION`, the function calls `deleteExpense` and passes in the `dataModel` object and the string str + "_exp".
* If `dataModel.type` is `Constants.REVENUE_COLLECTION`, the function calls `deleteRevenue` and passes in the `dataModel` object and the string str + "_exp".

#### deleteWithdrawal

This method is used to generate a pdf report of a withdrawal and delete it. It takes in two parameters, the D`ataModel` object which contains the withdrawal data and the `str` which is a string that is used to name the report. The method creates a list of `ReportModel` objects and populates it with the data from the `DataModel` object. It then calls the `generateReport(listWDReport, name)` method to create the pdf report, with the list of `ReportModel `objects and the name of the report being passed as parameters.


#### deleteExpense 

This method is used to generate a pdf report of an expense and delete it. It takes in two parameters, the `DataModel` object which contains the expense data and the `str` which is a string that is used to name the report. The method creates a list of `ReportModel` objects and populates it with the data from the `DataModel` object. It then calls the `generateReport(listExpReport, name)` method to create the pdf report, with the list of `ReportModel` objects and the name of the report being passed as parameters.

#### deleteRevenue

This method is used to generate a pdf report of a revenue and delete it. It takes in two parameters, the `DataModel` object which contains the revenue data and the `str` which is a string that is used to name the report. The method creates a list of `ReportModel` objects and populates it with the data from the `DataModel` object. It then calls the `generateReport(listReport, name)` method to create the pdf report, with the list of `ReportModel` objects and the name of the report being passed as parameters.

`generateReport(listReport, name)` is method which actually generate pdf report it is defined in `BaseFragmentMain`

## AddExpenseExtension 

It is an extension class for `AddExpenseFragment` it handle different functionalities like initialization of click listeners and radio buttons also validate the input fields 

#### initilizeRadioButtons

It initializes the radio buttons and adds listeners to them. It is used to handle the behavior when the user selects the radio button for "Yes" or "No" in the expense form.
The function first sets a listener for the "Yes" radio button, which, when selected, enables the user to enter a partial payment amount and displays the "From where was the amount paid" field. It also calculates the balance based on the total expense and the amount paid, and updates the UI accordingly.

The function also sets a listener for the "No" radio button, which, when selected, hides the "From where was the amount paid" field, clears any entered text, and updates the UI accordingly.

The function also removed the `TextWatchers` when the "No" button is selected, and handle the case when the expense is fully paid or partially paid.

#### setupDropDowns

This method is used to set up the dropdown menus in the `AddExpenseFragment`. It sets up the dropdown for the expense type using the `expenseTypeEdit`, `EditText`. When the user clicks on the `EditText`, it calls the `setOnClickListener` method which will show a list picker dialog with the options for expense types. The options are read from the `expense_type` array resource and are displayed in the dialog along with their icons. The user can select an option from the list and the selected option will be set as the text of the `expenseTypeEdit`, `EditText`. The `sectorNameInput` `ImageView` is used to indicate that the `EditText` is a dropdown by setting an end icon.


#### showListPicker

It is helper function to open `BottomSheet` which contains a list of options to be selected from it takes many parameters: 

* `activity: Activity`: The activity calling this function. It is used to inflate the layout and create the dialog.
* `title: String`: The title to be displayed on the top of the dialog.
* `iconsIds: IntArray`: An array of icons that correspond to the options in the list. The icons will be displayed next to the options.
* `modelList: List<String>`: The list of options to be displayed in the dialog.
* `showSearch: Boolean`: A flag that indicates whether a search bar should be displayed at the top of the dialog.
* `onDialogItemClickListener`: A callback function that will be called when an option is selected. The selected option and the dialog will be passed as arguments to the callback function.<br/>

It sets up a bottom sheet dialog and inflates the layout, sets the title and options list, and sets up the icons and search bar if needed. It also sets up a listener for when an option is selected, it will call the callback function passed as an argument to the function and passing the selected item and the dialog as arguments.

#### initClickListeners

This function sets up click listeners for various UI elements in the `AddExpenseFragment`.

* `revenuesScanInvoice`: button, when clicked, will open a file selection dialog for the user to select an image file. It also sends a `Mixpanel` event "ExpenseSubmissionByInnerScreenScan"
* `btnScanReceipt`: button, when clicked, will open a file selection dialog for the user to select an image file. It also sends a `Mixpanel` event "ExpenseSubmissionByScan"
* `btnAddManually`: button, when clicked, will hide the `mainLayoutSelection` view and show the `mainLayoutAddDetails` view. It also sends a `Mixpanel` event "ExpenseSubmissionManually"
* `btnPickImage`: button, when clicked, will open a file selection dialog for the user to select an image file. It also sends a `Mixpanel` event "ExpenseSubmissionByDocument"
* `expenseDateButton`:  button, when clicked, will open a date picker dialog for the user to select a date. The selected date will be displayed on the button and stored in the `expenseViewModel`.
* `textLearnMore`: text view, when clicked, will open a video dialog with the video of "Adding Expense"
* `textLearnMoreExpOcr`: text view, when clicked, will open a video dialog with the video of "Adding Expense Ocr"
* `submitBtn`: button, when clicked, will validate the expense data and if the data is valid, an expense will be added or updated and `Mixpanel`, `AppFlyer` and `Facebook` events will be sent. It also sends a `Mixpanel` event "SubmitExpense" and starts a `Mixpanel` timer "SubmitExpenseTime"<br/>

This function is used to manage the various click events for the UI elements in the `AddExpenseFragment` of the app. Each button has its specific functionality when clicked, whether it's to open a dialog, navigate to a different screen, or submit data to the server. Also it has the functionality to show video dialogs and send the events to analytics tools.

#### showFileSelectionDialog

This function is a member of the `AddExpenseFragment` class. It is used to show a dialog that allows the user to select between taking a picture using the camera or selecting an image from the device's gallery.

First, it initializes a `SelectOptionsBottomSheet` dialog with a callback function. The callback function is called when the user selects one of the options in the dialog.

Then it checks the permission of camera and storage to access the device's camera and gallery. It uses the `PermissionsHandler` class to handle the permission request and callbacks.

The dialog is then shown to the user. When the user selects one of the options, the callback function is called with the option selected by the user. Depending on the option selected, either the device's camera or gallery is opened for the user to take a picture or select an image.


#### showPaymentEdit

This function takes in two parameters: `paymentHistory` of type `PaymentHistory` and `position` of type `Int`. It creates a `PartialPaymentsEditDialogue` object and shows it as a dialog box on the screen. <br/> 
The `PartialPaymentsEditDialogue` is a custom dialog box used to edit a specific payment in the `PaymentHistory` list. <br/>
The `PartialPaymentsEditDialogue `takes in four parameters: 
* `activity` which is used to inflate the dialog box. 
* `getRemainingBalance` is the remaining balance of the expense after the payment made. 
* `allFounders` is a list of all founders in the app.
* `paymentHistory` is a payment need to be edited. <br/>

`PartialPaymentsEditDialogue's` callback function that is called when the user submits the edited payment. The callback updates the `dialoguePayments` and updates the text of the `particalPayment.editText`. It also calls the function updateNode which update the values in `PartialPaymentAdapter`.

#### addExpense 

This function is used to add an expense. It extends the `AddExpenseFragment`.

It first checks if the user's plan is of type 'Free' and if it is, it automatically sets the radio buttons 'rbYes' and 'rbCompanyAccount' to checked and sets the partial payment to 0.

It then retrieves the expense data model from the `expenseViewModel` and retrieves the founder key for the founder name entered in the `etFounderName`, `EditText`.

If the partial payment entered in the `particalPayment`, `EditText` is greater than 0, it adds a new `PaymentHistory` object to the expense data model's 'paymentHistory' list with the current date, the value of the partial payment, the founder key, and a 'whoPaid' value depending on whether the 'rbCompanyAccount' or 'rbFounderAccount' radio button is checked.

It then sends `MixPanel` events with the expense amount, and adds the expense data to `FireStore`. It also calls the function `pdfForGrowing()` after the data has been added.
 
#### getData

This function retrieves data passed in through a bundle from a previous fragment and sets the data in the corresponding fields in the current fragment. If the data passed in is for editing an existing expense, it will set the visibility of certain views and make certain fields non-editable.

#### setData

This method sets the data in the corresponding fields using the data passed in through the `dataModel` parameter.


#### setupDropDownsFounder

This method sets up the functionality for the founder name `dropdown`, including the ability to add a new founder and select a founder from a list of existing founders.


## IncomeExtension

The IncomeExtension class is an extension of the AddIncomeFragment. It is responsible for handling the user interactions and logic related to adding an expense in the Metric app.

#### initilizeRadioButtons

This function initializes the radio buttons in the `AddRevenueFragment` of the app. It sets up the listeners for when the "yes" radio button is checked and the "no" radio button is checked. When the "yes" radio button is checked, it shows additional fields such as the "from where amount paid" section and a "partial payment" field. It also sets a text watcher for the revenue amount and partial payment fields to update the remaining balance accordingly. When the "no" radio button is checked, it hides these additional fields and sets the revenue model's `isAmountPaid` status to "not paid." It also sets up the payment history and total received amount fields.

#### initClicks

This method in the `AddRevenueFragment` class is used to initialize various click listeners for elements within the fragment's layout.

* `productInputLayout.setEndIconOnClickListener`: This click listener sets an end icon on the product input layout, which when clicked will clear the text of the product name and call the `removeProduct()` method.
* `btnAddManually`: This click listener is for the "Add Manually" button, when clicked it will hide the `mainLayoutSelection` layout and make the `mainLayoutAddDetails` layout visible. It also sends a `MixPanel` event "IncomeSubmissionManually" and sets the `revenueViewModel.incomeDataModel.selectionType` to `Constants.MANUAL`.
* `textLearnMore.setOnClickListener` : This click listener is for the "Learn More" text, when clicked, it opens a `VideoDialog` with the url `Constants.IncomeUrlManual`, title "Adding Income" and an empty description.
* `textLearnMoreOcr`: Similar to the above click listener, this click listener is for the "Learn More" text, when clicked, it opens a `VideoDialog` with the url `Constants.IncomeUrlOcr`, title "Adding Income" and an empty description.
* `revenueDateButton.setOnClickListener` : This click listener is for the "Revenue Date" button, when clicked it shows a Material Date Picker and sets the selected date to` revenueViewModel.incomeDataModel`.date and the text of the button to the selected date in "dd-mm-yyyy" format.
* `btnScanReceipt`: This click listener is for the "Scan Receipt" button, when clicked it sends a `MixPanel` event "IncomeSubmissionByScan" and sets the `revenueViewModel.imageType` to `ImageType.OcrImg`. It also calls the `showFileSelectionDialog()` method to upload image either from camera or gallery.
* `revenuesScanInvoice`: his click listener is for the "Scan Invoice" button, when clicked it checks if the user's plan is `Constants.PLAN_TYPE_Free` and if not, it sends a MixPanel event "IncomeSubmissionByInnerScreenScan" and sets the `revenueViewModel.imageType` to `ImageType.OcrImg`. It also calls the `showFileSelectionDialog()` method to upload image either from camera or gallery. If the user's plan is `Constants.PLAN_TYPE_Free` it will navigate to the Upgrade page.<br/>

at the start of the method `setupDropDowns()` is called which sets up the dropdown menus in the layout.

#### showFileSelectionDialog

It is used to show a bottom sheet dialog for selecting options for picking an image (either from camera or gallery) in the `AddRevenueFragment`.

It first creates an instance of `SelectOptionsBottomShee`t, which is a custom bottom sheet dialog that provides options for the user to select either the camera or the gallery.

It request permission and check if permission is granted or not using `PermissionHandler` class.

It then requests for permissions for reading media images and camera access. If the permissions are granted, it opens the camera or the image picker (depending on the user's selection) by calling the `openCamera` or` openImagePicker` method of `imagePickerHelper`.

It also handle the case when permission is denied and user has selected "Don't ask again" option.

It also hid the bottom sheet dialog on user's selection.


#### showPaymentEdit

This method is used to display a custom dialog box `PartialPaymentsEditDialogue` that allows the user to edit payment information.

The method accepts two parameters:

* `paymentHistory`: an instance of the `PaymentHistory` class, which contains information about a specific payment such as the amount, date, and payment method. 
* `position`: an integer representing the position of the payment in the list of payments.

It first checks if the current activity is not null, then creates an instance of the `PartialPaymentsEditDialogue` class and passing the following parameters:

* `activity`: a reference of current activity 
* `getRemainingBalance()`: an integer representing the remaining balance of the revenue.
* `allFounders`: list of all founders 
* `paymentHistory`: the payment history of which you want to edit.

and `PartialPaymentsEditDialogue` calls a lambda function on callback which is called after user saved the values and this callback calls a method `updateNode()` to update the values in `recyclerview`.


#### setupDropDowns

This method is used to set up the functionality of the "Founder Name" dropdown in the app.

When the user clicks on the `etFounderName` input layout, the text field is clicked. A dialogue box called `FounderNamesDialogue` is shown. This dialogue box displays a list of all the founders available in the app, and allows the user to select a founder from the list or add a new one. When a founder is selected or added, the text field is updated with the selected founder's name.

This method also sets up the functionality for adding a new founder. It uses the `addFounder` function from the `mainActivityViewModel` to add the new founder to the app and updates the list of available founders in the `FounderNamesDialogue` accordingly.


#### addIncome

This method is to handle the logic of adding new income/revenue. It then retrieves the key of the founder from the inputted name and creates a new `PaymentHistory` object with the current date, the inputted partial payment amount, the founder's key, and the payment source (company or founder account). If the income has an invoice, it sends `MixPanel` events with the customer name.

It also sends `MixPanel` events with the income amount. Finally, it calls the `addDataToFireStore()` function to add the income data to `Firestore`, with a callback function to run the `pdfForGrowing()` function.


#### setData(revenueModel)

This method is used to set data to the `AddRevenueFragment` UI elements. It takes in a single parameter `revenueModel` which is of type `RevenueModel`. Inside the method, the visibility of certain UI elements is set, text is set to various `editTexts`, and the payment history is displayed. It also checks the user's plan type and updates the UI accordingly. This method is used to update the UI with the data of a previously saved revenue, when the user wants to edit that revenue.

#### setData(productModel)

This method is used to set the data for a particular `ProductModel` object in the UI. The method takes in a single parameter product which is an object of the `ProductModel` class.
There is an inline function `okClick` which is used to set the data in the product view.
If `imageType` is `OCR`  then it ask user that they want to update values or not.
It also called a method `setDataInProductView` to set the data in UI of product. 

#### setDataInProductView

This method is used to set the data in the product view, it takes in a `ProductModel` as an argument which contains details about the product.
It also sets up listeners for the add, minus and edit icons to increase or decrease the values it opens the `ProductDialogue` dialog which allow the user to edit product details. 

#### removeProduct

This function is used to remove a product from the revenue view. 
It set all values to default. 
clear edit text text and set the item count to 1, also set `DirectExpenseModel` instance to empty.

This function is typically called when a user wants to clear the product information from the revenue view.
