# Spectral sensor data

****Storing spectral data****
* Management Tips:
    - Always back up all data to at least 2 separate locations
        * If more than two locations are being used to save data, it is also good practice to have an easily-accessible document to track what device holds which projects for quick reference
    - Store data in the file format Client/Company --> Project --> Location of Flight --> Date
        * This depends on your application and purpose for the data and who the end user is. Project can be replaced with purpose (e.g. "Crop Monitoring" or "Utility Inspection") or Client/Company can be negated if the there are not multiple projects for one client. (See [File Organization of Spectral Data](https://github.com/RDA-sUAS-Data-IG/sUASData/issues/5))
        * Storage needs to make sense so that someone not directly related to the data management process can go select a specific data set
        * Typical date convention: Year.Month.Day. This is the easiest way to locate data that is being compared over a period of time, or where the end user know the date in which the operation was flown
    - Keep all "raw" imagery 
    - Metadata to keep (in the form of filenames)
        * Date of flight (year.month.day)
        * Platform utilized
        * Altitude flown
        * Sensor type
        * Location
        * Pertinent weather information (anything that will affect the data output-- clouds, excessive wind, etc...)
           - This may not be necessary if this kind of metadata is already being saved in conjunction with the data collected
        * See [UAS Metadata for Spectral Sensing](https://github.com/RDA-sUAS-Data-IG/sUASData/issues/6)
    - Use metadata information to name exports of data to efficiently describe the data set
        * Year.Month.Day, location, platform, sensor, altitude, additional descriptor(s)
            - For example, an exported orthomosiac would have the name: *2017.06.21 FarmLocation S1000 RedEdgeNIR 400ft Windy*
            - Additional descriptors can tell the end user why the data set turned out the way it did. "Windy" can indicate that some of the pictures couldn't stitch together, which would explain why there would be holes in a data set
            - Metadata should be arranged in a way that makes sense for the project. If the main goal of a dataset is to compare outputs of different altitudes then move the atltitude in the front of the name, or put it last, so that it can be quickly spotted.
     - When working with photogrammetric processing software (in which you cannot just 'undo' mistakes), save new files along the way with a descriptor at the end
        * Example: 2017.06.21 Pix4dDataset Before Refinement
        * Once desired outputs are exported these files can easily be deleted using the end descriptor to save space
        * See [Data Processing Software for Spectral Sensing](https://github.com/RDA-sUAS-Data-IG/sUASData/issues/7) for discussion on data processing software
* Outline of suggested file format naming:
    - Project/Customer
      * Platform
         - Date, Location, Sensor (if same sensor was used for all flights that day)
            * Altitude
            * GCP
                - Sensor
                    * Raw
                    * JPEG
                    * Video
                    * Exports 
                    * ...
    - This is a good example for organizing data in which data from different platforms have different applications, and different sensors that may be flown at different altitudes on one day at one location. File formatting should be made standard across all projects and naming conventions should make sense so that someone outside of the project could go in and locate a specific data set.



        