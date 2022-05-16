**Manifest**
- Add internet, wifi, Network permission to app
- set applogo icon by access mipmap folder

**Main activities**
- Create listview
- Create an adapter to call listitem
- Create one API to call album data 
- Display the album title with API using GET method passing **usrid** value-1 in API
- Create a method to sort ArrayList and display album list data in an alphabetical manner
- Set customized toolbar with appicon and app name
- With click event of album passed **albumid** with URL using GET method

**Grid activities**
- Create gridview
- Create an adapter to call griditem
- Create one API to call photo data of a particular album using album id
- Display photos with the title 
- Create a method to sort ArrayList and display photo list data in an alphabetical manner
- Set customized toolbar with back button and app name and home button
- By using the home and back button we can move to the back page or main page
- By clicking on a photo from gridview, it displays a photo image in the dialog box, and to close the dialog box click on a close button from the top right

**Model**
- Create model to access data from API and generate getter method to set data in adapter
- AdminAPI class to set get post patch method to access API
- Generate service generator to directly access retrofit http class for call API for multipart data, simple data
- APIURLs class to declare all Url and access to it
- Internet custom class to call check internet connectivity for API

**User Interface**
- Used customized font
- Create custom class and xml drawable xml file for UI
- Generate custom toast layout xml file

**Dependencies**

1. _**For custmize toolbar**_
    implementation 'androidx.appcompat:appcompat:1.0.0-alpha3',
    implementation 'androidx.appcompat:appcompat:1.3.0'
1. _**For UI use  to create cardview**_
    implementation "androidx.cardview:cardview:1.0.0",
1. _**Retrofit For Api Integration**_
    implementation 'com.squareup.retrofit2:converter-gson:2.9.0',
    implementation 'com.squareup.retrofit2:retrofit:2.9.0',
    implementation 'com.squareup.okhttp3:logging-interceptor:4.9.0'
1. _**Picasso library to display Image**_
    implementation 'com.squareup.picasso:picasso:2.8'