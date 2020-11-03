
### In this file i will document all API data that i require to achieve my goals.

## Specifications Parking area

**Specifications belonging to a parking area or garage, like the amount of parking spots and electric charging poles.**

  API link: _https://opendata.rdw.nl/resource/b3us-f26s.json_ 

  #### Required data from this API:
 
  AreaID - _Identifying code of a parking area or facility._

  AreaManagerID : _Identifying code of an owner/manager or parking-facilitator._

  Capacity - _The amount of parking spots in a parking area or facility._


## Geo Parking Garages

**Geographical data chart containing the locations of parking garages**

  API link: _https://opendata.rdw.nl/resource/t5pc-eb34.json_

  #### Required data from this API:

   AreaDesc : _Name of area._
 
   AreaID - _Identifying code of a parking area or facility._   

   AreaManagerID : _Identifying code of an owner/manager or parking-facilitator._

   Location : _Location in Longitude/Latitude_
   
   UsageID : _Description of the area._

## Fare Calculations

**The fare calculations with which the price of a parking privilege is decided.**  **Every parking owner can decide their own fare**  

  API link: _https://opendata.rdw.nl/resource/nfzq-8g7y.json_ 

  ### Required data from this API:

  AreaManagerID : _Identifying code of an owner/manager or parking-facilitator._

  FareCalculationCode : _Code of a certain price calculation._
 
  FareCalculationDesc : _The description of a certain price calculation._


  
  
  
