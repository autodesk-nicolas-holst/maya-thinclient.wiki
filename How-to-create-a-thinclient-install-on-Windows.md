First you need to install the application on the donor machine.

Once it's been installed you copy across a number of folders either to a network location or directly to another machine (these are the names I used, feel free to use other ones if they make more sense):
* C:\Program Files\Common Files\Autodesk Shared\Adlm\ -> c_programfiles_commonfiles\Adlm\
* C:\Program Files\Common Files\Autodesk Shared\CLM\ -> c_programfiles_commonfiles\CLM\

* C:\Program Files\Autodesk\[Application Name] -> c_programfiles_autodesk\[Application Name]

* C:\ProgramData\Autodesk\Adlm -> c_programdata_autodesk\Adlm\
* C:\ProgramData\Autodesk\CLM -> c_programdata_autodesk\CLM\

In order to be able to run this one the other machine we need to tell the application where to look for the licensing related files, you do this by editing the thinclient.xml file, the main paths are:

C:\Program Files\Common Files\Autodesk Shared\AdlM\:

`ADLM_COMMON_BIN_LOCATION D:\d\thin_client\c_programfiles_commonfiles\mayapr91\AdlM\R14`

`ADLM_COMMON_LIB_LOCATION D:\d\thin_client\c_programfiles_commonfiles\mayapr91\AdlM\R14`

`ADLM_COMMON_LOCALIZED_DATA_LOCATION D:\d\thin_client\c_programfiles_commonfiles\mayapr91\AdlM\R14`

C:\ProgramData\Autodesk\Adlm\:

`ADLM_ERROR_TABLE_LOCATION D:\d\thin_client\c_programdata_autodesk\mayapr91\AdlM`

`ADLM_PIT_FILE_LOCATION D:\d\thin_client\c_programdata_autodesk\mayapr91\AdlM`

`ADLM_CASCADE_FILE_LOCATION D:\d\thin_client\c_programdata_autodesk\mayapr91\AdlM`

`ADLM_APPLICATION_ERROR_LOG_FILE D:\d\thin_client\c_programdata_autodesk\mayapr91\AdlM`

C:\Program Files\Common Files\Autodesk Shared\CLM\ (and its subfolders):

`CLM_COMMON_BIN_LOCATION D:\d\thin_client\c_programfiles_commonfiles\mayapr91\CLM\V5\MSVC14`

`CLM_COMMON_DATA_LOCATION D:\d\thin_client\c_programdata_autodesk\mayapr91\CLM\V5`

`CLM_LGS_FOLDER_LOCATION D:\d\thin_client\c_programdata_autodesk\mayapr91\CLM\LGS`


Then to run you create a batch file with the following content:

`set BASEFOLDER=D:\d\thin_client\c_programfiles_autodesk\mayapr91`

`set AUTODESK_ADLM_THINCLIENT_ENV=D:\d\thin_client\mayapr91.xml`

`set ADSKFLEX_LICENSE_SERVER=2080@10.146.127.58`

`"%BASEFOLDER%\bin\maya.exe" `

The idea was to use the BASEFOLDER everywhere in the thinclient.xml file so that you can use a standard file which is the same across all releases. Check the linux Maya flavour for more details.