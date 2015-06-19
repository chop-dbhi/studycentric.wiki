StudyCentric is available as a Docker image. Instructions for docker deployment can be found in the main README. The following instructions apply only for non-docker deployment.

## Requirements

1. [requests](http://docs.python-requests.org/en/latest/) >= 1.2.0
1. [django](https://www.djangoproject.com/) (tested with 1.5)
1. [pydicom](https://code.google.com/p/pydicom/) >= 0.9.8
1. [gdcm](http://gdcm.sourceforge.net/wiki/index.php/Main_Page) with python wrappers >= 2.2.3. See installation instructions in the INSTALL.txt file that comes with the source package (the instructions on the wiki are not as complete). Or see the section [installing gdcm in a virtualenv](#installing-gdcm-in-a-virtualenv) for assistance installing gdcm. On Linux and OS X, the following were required to build.
 1. swig >= 2.0.9
 1. cmake

## Installing a server

The server is a simple django application. There are many different ways to deploy a django application in production so it won't be covered here, but the application directory in the repository is server/. Some sample nginx and uwsgi configurations are included in the project, but they are optional.

There are a few configuration variables that need to be set in the settings.py file.

* SC\_DICOM\_SERVER: hostname of your DICOM server
* SC\_DICOM\_PORT: DICOM port of your DICOM server
* SC\_WADO\_SERVER: hostname of your WADO server. Should be the same as your DICOM server.
* SC\_WADO\_PORT: WADO port on your DICOM server.
* SC\_WADO\_PATH: path the WADO server is mounted at. Usually /wado.
* AET : the [Application Entity](http://www.dabsoft.ch/dicom/8/C.1/) of your DICOM Server

#### Creating a virtualenv and installing dependencies

All dependencies except gdcm can be installed by creating a virtualenv and executing the following command from the root of the github repo

    pip install -r sc_server_django/requirements.txt
    
Because gdcm is a c library with python wrappers, installing it is a bit more manual.

##### Installing gdcm in a virtualenv

Following the gdcm installation instructions should work fine, but this section will provide a little more assistance.  These instructions assume a unix-like environment.

1. Create your python virtualenv and activate it. Making the root of the git repository your virutalenv root is probably the easiest.
1. Make sure cmake and swig are installed.
1. Download gdcm and unzip it. Rename the directory it unzips into to `gdcm`.
1. Create a directory at the same level as the `gdcm` directory called `gdcmbin` and descend into it.
1. Run the following commands
   1. ccmake ../gdcm
        1. A configure app will open up. Make sure to turn on python wrappers and shared libraries. It's a little tricky, but just follow the instructions at the bottom of the screen.
   1. make
1. Copy the following files from `gdcm/bin` to your virtualenv's `site-packages` folder.
   1. gdcm.py
   1. gdcmswig.py
   1. _gdcmswig.so

*Note* in the most recent version of GDCM we have tested (gdcm 2.4.4 with Swig-3.0.5) on REDHat I ran into two problems.

1. gdcmswig.py uses the reserved Python keyword "as" for a variable name in the function SetAbstractSyntax. This needs to be changed to something else. Anything should do. It needs to be changed in the function body as well. I have opened a [ticket](https://sourceforge.net/p/gdcm/bugs/345/) and it should be fixed soon.
1. Segmentation Fault caused by code in the function System::GetLocaleCharset() in Source/Common/gdcmSystem.cxx. This has to do with the c system call setlocale returning NULL. On our particular machine we needed to set LC_CTYPE="en_US.UTF-8" in `/etc/sysconfig/i18n`. Thanks to [stackoverflow](http://serverfault.com/questions/320971/centos-6-and-locale-error). On your system you will need to resolve any errors that calling `locale` at the command line returns.

#### Requiring Authorization
The original intention of StudyCentric was to make it a simple JavaScript/HTML only app that hits a simple web service only when absolutely required for browser limitations or performance reasons. If that is all you need, you can still do this. Simply run the service as is. Realistically, because of the nature of this type of application, you may have authorization requirements. You can accomplish this at the webserver level with something like http basic auth, but for a better user experience the python backend can be configured to require authentication. There is a setting for the python server that will essentially turn the app into a django app that requires the user to authenticate. Basically, instead of pointing users to the StudyCentric index.html static file, you point them to a url endpoint `app/` that will require authentication before showing anything. 

##### Enabling authorization
As this turns the project into a more complex django application, this may require some knowledge of django, but this guide will try to walk through all the steps.

1. Set the `LOGIN_ENABLED` setting to `True` in your django settings.py file. 
1. You need a django database backend to hold the authorization and session information (this is required by django when you use its authorization features). By default, StudyCentric will just use sqlite, but you can also change that in your settings.py file.
1. As is typical with django deployments, the actual client static files are not served up by django. You should serve them up with a webserver like apache or nginx. You will need to set the `STATIC_URL` settings in the django settings file to point to the url you are serving the client static files from. The only static file that django will serve up in LOGIN_ENABLED mode is the main index.html for the application. This is because we want to require that the user authorize before using the client at all.

Execute the following command `./run-syncdb.sh`

Then deploy the django app as usual. For testing you can use

     ./run-server.sh

to bring up a local instance running on port 8000.


## Installing the client
The StudyCentric client is written entirely in JavaScript and HTML. It can be installed by serving the client directory from your preferred web server.

### Configuration
In client/js/ there is a JavaScript file called config.js: 

```javascript
// Configuration Options for StudyCentric
define({
    StudyCentricProt:"http",
    StudyCentricHost:"localhost",
    StudyCentricPath:"",
    StudyCentricPort:80,
    WADOHost:"localhost",
    WADOPort:8080,
    WADOProt:"http",
    WADOPath:"wado",
    InstanceThumbNailSizePx:100,
    SeriesThumbNailSizePx:150,
    DefaultImgSize:128,
    ImagesPerRow:3,
    DisableClinicalWarning:false,
    MeasurementPrecision:1,
    JSONP:1,
    HoverColor:"#FFAA56",
    HintColor: "#FFFFFF",
    MeasurementColor: "#00FF00",
    png: false,
    EnableReportConcern:false,
    ReportConcernUrl:"../concerns/",
    ReportConcernEmail:"Enter Email"
});
```
This file must be configured properly to match your PACS server and StudyCentric Server configuration. Descriptions of each option are outlined below:

* StudyCentricProt: This must be set to the protocol you are using to serve the StudyCentric server (either http or https)
* StudyCentricHost: This host of your StudyCentric server
* StudyCentricPath: The url path to the StudyCentric server
* StudyCentricPort: The port you are serving the StudyCentric server from
* WADOProt: The protocol you are serving the WADO service from (http or https)
* WADOHost: The hostname of your WADO server
* WADOPath: The url path to your WADO server
* WADOPort: The port of the WADO service (by default on DCM4CHEE this is 8080)


The next five options affect the appearance of the client:

* InstanceThumbNailSizePx: This controls the size of the image thumbnails that appear in the right-hand side series preview drawer.
* SeriesThumbNailSizePx: This controls the thumbnail size for the Series thumbnails displayed on the left-hand side of the screen.
* DefaultImgSize: This controls the default image size of the displayed image in the center of the screen.
* ImagesPerRow: This controls the number of images displayed per row in the right-hand side series preview drawer.
* DisableClinicalWarning: This controls whether StudyCentric will prompt the user to agree that it is not to be used for clinical or diagnostic purposes. The default is false, so the user will be prompted each time they use the application. It is recommended that this default be used.
* MeasurementPrecision: This determines the number of decimal places shown in in the distance measurements (in mm or pixels). It is very important to keep in mind that the measurement tool is not high quality and is not meant to be used for diagnosis. The appearance of images can change across different browsers because StudyCentric requests lossy jpegs from the PACS and interpolation algorithms vary. Care should be taken to not provide a false sense of accuracy by providing more precision than the data and image actually provides.


### Report a Concern Feature
The last three options affect an optional "Report a Concern Feature". This is meant to help screen studies for potential Protected Health Information. If enabled, this places a button at the top of the screen labeled "Report a Concern". If the user clicks the button while viewing a study it will POST a JSON object to the configured URL to inform you that something in the study requires attention. *Please note that the HTTP service receiving this POST is not part of StudyCentric, you would need to provide it.* The feature is intended for use when StudyCentric is part of a larger PHI screening application. The ReportConcernEmail is displayed to the user in a message asking them to e-mail the study information only if the POST fails.

The JSON object sent is as follows:

```javascript
{
  document: <HTML document containing a link to the study and the image the user was viewing>,
  comment: <Comment entered by the user when they clicked the report button>	
}
```

# Troubleshooting
## Python server
* `No module named site found` when running ./run_server.sh

 The cause of this is likely that your servers/uwsgi/local.ini file is not pointing the correct location of your python virtualenv. The `virtualenv` variable must point to the root of your python virtual environment.
* run_server.sh says no app is found. The web browser shows a 'Server error encountered' message when you try to go to the app

 The cause of this is likely that your uwsgi `chdir` variable is not pointing to the correct directory location. This must point to the directory that contains the file `wsgi.py`.

## General issues
* The page loads, but it is completely blank (no series images load along the left hand side)

 Verify that your StudyCentricHost and your WADOHost variables in the client/js/config.js file are pointing to the correct respective servers. Also verify the associated Port variables.
* The page loads fine, but when you choose a series from the left, the first image does not appear in the center pane
 
 In `client/js/config.js` try changing `JSONP` to `true`. The is likely a CORS (Cross Origin Resource Sharing) issue, and this should fix it.