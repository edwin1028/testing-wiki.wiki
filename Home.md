# Creating your first app
Create an app with no coding required! Havi provides series of steps that will guide you through entire app set up.

![image](https://github.com/chugo-admin/havi/assets/47452872/56165648-c6e7-46b6-b261-914871022caa)

With just few steps your app is ready to use!

![image](https://github.com/chugo-admin/havi/assets/47452872/1e54b048-db6b-4df7-af5c-351168d0a108)

## How to build an app

### 1. Start Create App
To open the app builder, click on the `Create App` button located at the upper-right corner. App created will be listed as shown on the image below.

![image](https://github.com/chugo-admin/havi/assets/47452872/128a6823-848a-4f7e-9967-afaadd2ca3b0)

After clicking on the `Create App` button a splash screen will appear, this indicates that you are now inside the app builder page.

![image](https://github.com/chugo-admin/havi/assets/47452872/771b6668-8564-4bd1-9aad-5f3f421bf099)

### 2. Application Details
The first step on building an app is the **Application Details**. On this step you need to define the app `Name`, `Description` and `Prefix`.

![app_details](https://github.com/chugo-admin/havi/assets/47452872/88f57504-be6f-4383-beb7-cceb32132196)

Note: prefix is essential when you are creating a form with a physical table bounded (e.g `prefix_form_name`). `Form Creation` will be on the later step.

### 3. User Interface
The second step will be the **User Interface**. On this step you will be able to configure what to present on the app front-end, this includes `Theming`, `Creation of Form` and `Event Trigger`.

![user_int](https://github.com/chugo-admin/havi/assets/47452872/e5833764-36bc-44e4-88fc-106eb22e5486)

After `Application UI` section, it is followed by the `Form Details` section which is required in order to create your first form.

![user_int_form_detail](https://github.com/chugo-admin/havi/assets/47452872/393adc77-8540-4bcd-9360-1bf3e88ef725)

As a continuation of our form set up, we have the `Form Input` section where you can define and manage inputs to be shown on the form. These inputs are used for data entry. 

![user_int_form_field](https://github.com/chugo-admin/havi/assets/47452872/e1f90a36-4b66-4959-ac91-513507ca9f21)

You can configure `Input Type` to display the widget that is suitable to manage the data. There are several `Input Types` from text, select and up to table. Other types can be seen on the image below.

![user_int_field_input_type](https://github.com/chugo-admin/havi/assets/47452872/4d054376-38b0-4695-8210-0b573cceb77c)

Select `Input Type` will require additional configuration as you have multiple option to render the selection list. 
* **Basic** will render simple selection with the same option value and label. 
* **Advance** will also render an option with specific value and label. 
* **Collection** as HAVi is able to create multiple Application and Form, this can be used as a reference to the selection list as long as collection exists on the same server.
* **API** will give you more flexibility when it comes to the source of selection, this will allow you to render a list from any source using API.

![user_int_field_select](https://github.com/chugo-admin/havi/assets/47452872/38e5baa8-f6b2-4cf5-8040-44ea76f7d26a)

Table `Input Type` is quite unique as it allows you create a table like structure with input allowing you to create sub `Input Type` except for table. Each input created under table will be treated as column.

![user_int_field_table_add](https://github.com/chugo-admin/havi/assets/47452872/37c95ed6-011c-4a14-b67b-eeb8879c615e)

![user_int_field_table_list](https://github.com/chugo-admin/havi/assets/47452872/90932446-cf36-4061-94a1-9095b468e502)

Also **Field Type** is necessary to know the type of data being stored. Types vary from the `Input Type` selection.

![user_int_field_type](https://github.com/chugo-admin/havi/assets/47452872/83005a1d-9947-4e42-bfc4-0fb20278f210)

Inputs created will be listed on the table section

![user_int_field_list](https://github.com/chugo-admin/havi/assets/47452872/185d88b7-cdd4-4f78-8897-9aab3fd74bc6)

After you are done with `Form Details` and `Form Inputs` section this by default will create a new collection and will create respective fields according to the defined `Form Inputs`.

Optional configuration is available to bind your form to an existing REST API. By providing the correct endpoint and response required by the app you can perform _Create_, _Read_, _Update_ and _Delete_ operation.

![user_int_api_source](https://github.com/chugo-admin/havi/assets/47452872/f284d7bb-131c-44c1-9e84-c5fe81f9f30a)

Endpoints will be pre-formatted when you enter on each REST operations

![user_int_api_source_all](https://github.com/chugo-admin/havi/assets/47452872/802224a1-3a83-4c2d-b64b-2230e9c8e9de)

Note: if option `Create with external API or Use existing collection` is checked new collection will not be created

Another additional feature includes creation of `Events Trigger` that will give you capability to fire an API for each configured events.

![user_int_event](https://github.com/chugo-admin/havi/assets/47452872/bbb7d152-07f9-4771-bc71-087c48ba5969)

You can configure an `Event Trigger` by setting up a Trigger (_before_ or _after_) and an Action (_create_, _update_ and _delete_)

All you need is the basic set up of an API including the Method, Endpoint, Request Headers and Request Body ss shown on the mages below.

![user_int_event_header](https://github.com/chugo-admin/havi/assets/47452872/a26ced5b-183e-466b-a43f-aa2ff84fc60d)

![user_int_event_body](https://github.com/chugo-admin/havi/assets/47452872/a361543d-9bc7-4c33-a2b6-2f94c3e7a2e5)

One additional feature is you can bind fields into the Endpoint, Request Headers and Request Body inputs by performing a `right click` to open the drawer containing all available variables to bind. This variables are replaced with the values from the from each time an event is triggered,

![user_int_event_bind](https://github.com/chugo-admin/havi/assets/47452872/8241367c-1984-4e48-85cc-d1b733fbcac7)

Note: variables can be inputted manually as long as it follows this format `{{variable}}`

Finally one of the most important aspect of `Event Triggers` is that can perform validation based on the API response. This validation can Prompt messages and are able to control the actions (_create_, _update_ and _delete_). 

![user_int_event_validation](https://github.com/chugo-admin/havi/assets/47452872/598619a0-7e5d-41ad-8c24-f8b94eca1d2a)

Note: by selecting before trigger you will have an additional option in validation as a callback whether to perform or not the desired action.

### 4. Features
The third step on builder page this will contain all available feature that HAVI can integrate into your App.

![feature](https://github.com/chugo-admin/havi/assets/47452872/a7818ff2-b280-453c-9d20-b01c46076aff)

Note: currently this feature is under development.

### 5. Review
Lastly the most obvious part is the review which will allow you to review all the set up you have done from step 1.

![review](https://github.com/chugo-admin/havi/assets/47452872/d7909a8b-f873-4f1f-b1ee-87db2a92bba0)

Click on the finish button to create you app.

![review_finish](https://github.com/chugo-admin/havi/assets/47452872/ae33257f-eeac-4aa0-ab44-dfdc482b50bf)

After app creation is done you will find your self back on the App List page

![created_app](https://github.com/chugo-admin/havi/assets/47452872/00fa5c39-0e49-4cd6-9d92-a9d2f62beb86)

Here you will be able to see all the apps created by HAVI and by clicking on `Launch` you will be able to use and login into the app

# Managing your app

## Understanding the Navigation

One of the most important parts of HAVI is the `Navigation` since it contains `Modules`, `Forms` and `Pages`.

![image](https://github.com/chugo-admin/havi/assets/47452872/f8f6c72e-3040-497f-9fb8-e4419e887af0)

Forms can belong under a `Module` or it can be displayed as stand alone `Form`. You can think of `Module` as a groupings for the `Forms`

![image](https://github.com/chugo-admin/havi/assets/47452872/9a41761e-af6f-40f3-986b-335fb056693e)

It also contains `Settings` which is necessary for you to configure you running app.

![image](https://github.com/chugo-admin/havi/assets/47452872/e95ab783-8f6a-4a33-b7f9-9d23495384d3)
