See https://github.com/asfadmin/SearchAPI/wiki/Adding-a-Dataset for similar guidance as it pertains to the Search API

# Metadata Parameters

|  **Mandatory**         |                                                                                                                      |   |
|---------------------|----------------------------------------------------------------------------------------------------------------------|---|
| dataset             | addl att ASF_PLATFORM or /Granule/Platforms/Platform/ShortName                                                               |   |
| downloadUrl         | /Granule/OnlineAccessURLs/OnlineAccessURL/URL                                                                                |   |
| fileName            | /Granule/OnlineAccessURLs/OnlineAccessURL/URL").split('/')[-1]                                                               |   |
| granuleName         | /Granule/DataGranule/ProducerGranuleId                                                                                       |   |
| groupID             | addl attr GROUP_ID or /Granule/DataGranule/ProducerGranuleId                                                                 |   |
| productID           | /Granule/GranuleUR                                                                                                           |   |
| productType         | addl attr PROCESSING_TYPE                                                                                            |   |
| productTypeDisplay  | addl attr PROCESSING_TYPE_DISPLAY                                                                                    |   |
| startTime           | /Granule/Temporal/RangeDateTime/BeginningDateTime                                                                            |   |
| wkt                 | /Granule/Spatial/HorizontalSpatialDomain/Geometry/GPolygon                                                                   |    |

| **Optional**          |                                                                                                                      |   |
|---------------------|----------------------------------------------------------------------------------------------------------------------|---|
| beamMode            | addl attr BEAM_MODE_TYPE                                                                                             |   |
| browse              | /Granule/AssociatedBrowseImageUrls/ProviderBrowseUrl/URL                                                                     |   |
| flightDirection     | addl attr ASCENDING_DESCENDING                                                                                       |   |
| flightLine          | addl attr FLIGHT_LINE                                                                                                |   |
| frame               | addl attr FRAME_NUMBER if addl attr ASF_PLATFORM in [Sentinel-1A, Sentinel-1B, ALOS] else addl attr CENTER_ESA_FRAME |   |
| missionName         | addl attr MISSION_NAME                                                                                               |   |
| orbit               | /Granule/OrbitCalculatedSpatialDomains/OrbitCalculatedSpatialDomain/OrbitNumber                                              |   |
| path                | addl attr PATH_NUMBER                                                                                                |   |
| polarization        | addl attr POLARIZATION                                                                                               |   |
| sizeMB              | /Granule/DataGranule/SizeMBDataGranule                                                                                       |   |
| stackSize           | addl attr INSAR_STACK_SIZE                                                                                           |   |
| thumb               | addl attr                                                                                                            |   |

|  **Dataset Specific** |                                                                                                                      |   |
|---------------------|----------------------------------------------------------------------------------------------------------------------|---|
| faradayRotation     | addl attr FARADAY_ROTATION                                                                                           |   |
| offNadirAngle       | addl attr OFF_NADIR_ANGLE                                                                                            