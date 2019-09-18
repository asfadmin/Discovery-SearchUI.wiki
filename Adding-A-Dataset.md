# Metadata Parameters

|  **Mandatory**         |                                                                                                                      |   |
|---------------------|----------------------------------------------------------------------------------------------------------------------|---|
| dataset             | addl att ASF_PLATFORM or /Platforms/Platform/ShortName                                                               |   |
| downloadUrl         | /OnlineAccessURLs/OnlineAccessURL/URL                                                                                |   |
| fileName            | /OnlineAccessURLs/OnlineAccessURL/URL").split('/')[-1]                                                               |   |
| granuleName         | /DataGranule/ProducerGranuleId                                                                                       |   |
| groupID             | addl attr GROUP_ID or /DataGranule/ProducerGranuleId                                                                 |   |
| productID           | /GranuleUR                                                                                                           |   |
| productType         | addl attr PROCESSING_TYPE                                                                                            |   |
| productTypeDisplay  | addl attr PROCESSING_TYPE_DISPLAY                                                                                    |   |
| startTime           | /Temporal/RangeDateTime/BeginningDateTime                                                                            |   |
| wkt                 | /Spatial/HorizontalSpatialDomain/Geometry/GPolygon                                                                   |    |

| **Optional**          |                                                                                                                      |   |
|---------------------|----------------------------------------------------------------------------------------------------------------------|---|
| beamMode            | addl attr BEAM_MODE_TYPE                                                                                             |   |
| browse              | /AssociatedBrowseImageUrls/ProviderBrowseUrl/URL                                                                     |   |
| flightDirection     | addl attr ASCENDING_DESCENDING                                                                                       |   |
| flightLine          | addl attr FLIGHT_LINE                                                                                                |   |
| frame               | addl attr FRAME_NUMBER if addl attr ASF_PLATFORM in [Sentinel-1A, Sentinel-1B, ALOS] else addl attr CENTER_ESA_FRAME |   |
| missionName         | addl attr MISSION_NAME                                                                                               |   |
| orbit               | /OrbitCalculatedSpatialDomains/OrbitCalculatedSpatialDomain/OrbitNumber                                              |   |
| path                | addl attr PATH_NUMBER                                                                                                |   |
| polarization        | addl attr POLARIZATION                                                                                               |   |
| sizeMB              | /DataGranule/SizeMBDataGranule                                                                                       |   |
| stackSize           | addl attr INSAR_STACK_SIZE                                                                                           |   |
| thumb               | addl attr                                                                                                            |   |

|  **Dataset Specific** |                                                                                                                      |   |
|---------------------|----------------------------------------------------------------------------------------------------------------------|---|
| faradayRotation     | addl attr FARADAY_ROTATION                                                                                           |   |
| offNadirAngle       | addl attr OFF_NADIR_ANGLE                                                                                            
