# Granularity considerations for CF

## 1. Introduction

The CF conventions allow multiple compliant ways to represent the same conceptual data. This flexibility is valuable, because different encodings may be appropriate for different production, exchange, storage, and analysis requirements.

At the same time, the choice of representation has important consequences for usability. Two encodings may both be CF-compliant, while differing substantially in the ease with which users and software systems can interpret, subset, visualise, aggregate, and otherwise process the data.

This document provides guidance on granularity choices for CF feature representations. It is intended to complement the CF conventions by describing factors that data producers should consider when choosing among compliant representations.

This document does not alter CF compliance requirements, deprecate any existing CF representations, or prescribe a single encoding for all cases. Instead, it offers guidance on the practical usability implications of different representation choices.

## 2. Scope

In this document, granularity refers to the level at which observational features are grouped and represented as data objects. This includes, for example:

- whether a representation contains a single feature or a collection of features;
- whether features are separated into individual files or other data objects, or grouped together;
- whether data with substantially different sampling characteristics are kept separate or combined.

At finer granularity, data are divided into smaller, more independently meaningful units; at coarser granularity, multiple units are represented together in a larger dataset.

In this context, granularity is distinct from CF compliance. Multiple representations at different levels of granularity may all be CF-compliant.

This document is primarily concerned with usability. It is not primarily concerned with discovery metadata, although granularity choices also affect such downstream activities.

## 3. Granularity principles and considerations

The following guidance considers granularity choices for observational features. In this guidance, an individual observational feature could represent an individual time series, profile, trajectory or collection of points representative of a single entity. In general, finer granularity SHOULD be preferred for data publication.  

Representations that closely match the conceptual structure of the data are generally easier to use and easier to support in software systems. If a file or other data object contains a single feature, such as one profile or one time series, its identity and extent are immediately clear. More highly grouped or compact representations may require additional interpretation before users or software can determine how many features are present, how they are organised, and how individual features can be accessed.

These differences affect a range of common tasks, including interpretation, subsetting, extraction, visualisation, transformation, and aggregation. Representations that require reconstruction of feature membership, observation order, or feature boundaries may increase implementation complexity and reduce consistency across tools and services. Simpler and more explicit representations can therefore improve both usability and interoperability. 

Combining data with materially different sampling characteristics in the same representation can further reduce usability. For example, combining time series with substantially different temporal resolutions in the same file or data object may make interpretation, extraction, and downstream processing more difficult. Similar considerations apply to other differences in sampling structure. Representing individual observational features separately allows users to work directly with individual observations without first having to select or extract them from a larger multidimensional dataset.

This also allows metadata applying to each record to be described directly, without requiring additional dimensions or structures to associate that information with particular records in a grouped dataset. It also allows metadata and provenance structures to differ between records where necessary. Individual observational features represent distinct records, each with its own sampling characteristics and operational history. For example, they may differ in their instrumentation, measurement procedures, calibration histories, sampling ranges and frequencies, and other associated metadata. 

Independent representation can provide a natural and flexible unit for data management. Individual features can be accessed, validated, corrected, reprocessed, distributed and archived without affecting other features. This is particularly useful where features have different sampling characteristics, coverage, instrumentation or operational histories.

Features stored in independent files can be readily selected and combined for joint analysis, including when they originate from different data providers, observing programmes or datasets. This provides considerable flexibility: users can assemble the particular combination of observational features required for an analysis, without being constrained by how the original data were grouped by their providers. It also avoids the need to extract features from files containing multiple stations before combining them with data from other sources. Keeping individual observational features independent therefore supports aggregation rather than hindering it.

Consequently, the fact that several observations are commonly analysed together is not, in itself, a reason to store them in a single file. The representation SHOULD reflect the observational features themselves, while aggregation can be performed according to the needs of particular analyses, which may span multiple data collections or projects. 

## 4. Applying granularity principles to selected data types

### 4.1 Time series

A single time series SHOULD be encoded in CF using a one-dimensional time coordinate and associated data variables.

```cdl
   dimensions:
      time = 100233 ;

   variables:
      float lon ;
          lon:standard_name = "longitude" ;
          lon:long_name = "station longitude" ;
          lon:units = "degrees_east" ;
      float lat ;
          lat:standard_name = "latitude" ;
          lat:long_name = "station latitude" ;
          lat:units = "degrees_north" ;
      float alt ;
          alt:long_name = "vertical distance above the surface" ;
          alt:standard_name = "height" ;
          alt:units = "m" ;
          alt:positive = "up" ;
          alt:axis = "Z" ;
      string station_name ;
          station_name:long_name = "station name" ;
          station_name:cf_role = "timeseries_id" ;
      double time(time) ;
          time:standard_name = "time" ;
          time:long_name = "time of measurement" ;
          time:units = "days since 1970-01-01" ;
          time:calendar = "proleptic_gregorian" ;
      float humidity(time) ;
          humidity:standard_name = "specific_humidity" ;
          humidity:coordinates = "time lat lon alt station_name" ;
          humidity:_FillValue = -999.9f ;
      float temp(time) ;
          temp:standard_name = "air_temperature" ;
          temp:units = "degree_Celsius" ;
          temp:coordinates = "time lat lon alt station_name" ;
          temp:_FillValue = -999.9f ;

   // global attributes:
      :featureType = "timeSeries" ;
```

This representation has a straightforward temporal structure, with a single time coordinate associated with the measured variables. Data can be accessed directly as conventional one-dimensional arrays, and the geographical coordinates and station identifier are associated directly with the observations. The time coordinate also provides an immediately understandable indication of the temporal extent of the time series.

### 4.2 Trajectories

A single trajectory SHOULD be encoded in CF using a one-dimensional time coordinate and associated data variables. This representation describes the trajectory as a sequence of observations ordered in time, with the geographical position and measured variables associated with each observation.

```cdl
dimensions:
      time = 42;

   variables:
      double time(time) ;
          time:standard_name = "time" ;
          time:long_name = "time" ;
          time:units = "days since 1970-01-01" ;
          time:calendar = "proleptic_gregorian" ;
      float lon(time) ;
          lon:standard_name = "longitude" ;
          lon:long_name = "longitude" ;
          lon:units = "degrees_east" ;
      float lat(time) ;
          lat:standard_name = "latitude" ;
          lat:long_name = "latitude" ;
          lat:units = "degrees_north" ;
      float z(time) ;
          z:standard_name = “altitude” ;
          z:long_name = "height above mean sea level" ;
          z:units = "km" ;
          z:positive = "up" ;
          z:axis = "Z" ;

      float O3(time) ;
          O3:standard_name = “mass_fraction_of_ozone_in_air”;
          O3:long_name = "ozone concentration" ;
          O3:units = "1e-9" ;
          O3:coordinates = "time lon lat z" ;

      float NO3(time) ;
          NO3:standard_name = “mass_fraction_of_nitrate_radical_in_air”;
          NO3:long_name = "NO3 concentration" ;
          NO3:units = "1e-9" ;
          NO3:coordinates = "time lon lat z" ;

   attributes:
      :featureType = "trajectory";
```

Representing a single trajectory as an individual feature makes its spatial and temporal extent explicit and allows its observations to be accessed and processed together. This is particularly appropriate where the trajectory represents a coherent observational record, such as measurements collected by a moving platform, autonomous vehicle or drifting instrument.

Where multiple trajectories are collected by the same platform, during the same deployment or as part of the same observing programme, they SHOULD generally be represented in separate files if they constitute independent observational records. Their shared origin or operational context does not, in itself, mean that they should be represented as a single feature. 

### 4.3 Profiles

The choice of representation for profile data should reflect the nature of the observational feature being described. In particular, the fact that multiple profiles were collected by the same platform, during the same deployment or as part of the same observing programme does not, in itself, mean that they should be represented together as a single feature. The relevant consideration is whether the profiles represent independent sampling events or are components of a larger observational feature.

An individual vertical profile SHOULD be encoded in CF using a one-dimensional vertical coordinate and associated data variables. This is the natural representation when the profile represents an individual sampling event at a particular location and time.

```cdl
   dimensions:
      z = 42 ;

   variables:
      int profile ;
          profile:cf_role = "profile_id" ;
      double time ;
          time:standard_name = "time" ;
          time:long_name = "time" ;
          time:units = "days since 1970-01-01" ;
          time:calendar = "proleptic_gregorian" ;
      float lon ;
          lon:standard_name = "longitude" ;
          lon:long_name = "longitude" ;
          lon:units = "degrees_east" ;
      float lat ;
          lat:standard_name = "latitude" ;
          lat:long_name = "latitude" ;
          lat:units = "degrees_north" ;
      float z(z) ;
          z:standard_name = "altitude" ;
          z:long_name = "height above mean sea level" ;
          z:units = "km" ;
          z:positive = "up" ;
          z:axis = "Z" ;
      float pressure(z) ;
          pressure:standard_name = "air_pressure" ;
          pressure:long_name = "pressure level" ;
          pressure:units = "hPa" ;
          pressure:coordinates = "time lon lat z" ;
      float temperature(z) ;
          temperature:standard_name = "air_temperature" ;
          temperature:units = "degree_Celsius" ;
          temperature:coordinates = "time lon lat z" ;
      float humidity(z) ;
          humidity:standard_name = "relative_humidity" ;
          humidity:long_name = "relative humidity" ;
          humidity:units = "%" ;
          humidity:coordinates = "time lon lat z" ;

   // global attributes:
      :featureType = "profile" ;
```

This representation has a straightforward vertical structure, with a single vertical coordinate associated with the measured variables. Data can be accessed directly as conventional one-dimensional arrays, and the geographical coordinates, observation time and profile identifier are associated directly with the observations.

For example, individual CTD casts collected at different stations during an oceanographic cruise SHOULD generally be represented as separate `profile` features in separate files. Each cast is an independently defined sampling event at a particular location and time. Although the casts belong to the same expedition and may be collected using the same instrument and procedures, their relationship to the ship's route is incidental: the route provides context for the expedition, but the casts do not collectively constitute a trajectory-based sampling feature. Representing them separately preserves each cast as an independent observational unit.

In contrast, where an instrument repeatedly samples a vertical profile at a fixed location, such as a moored instrument measuring temperature and salinity at the same depths every 15 minutes, the observations SHOULD be represented as a single `timeSeriesProfile` feature. The repeated profiles are components of one time-dependent observational feature, with a common spatial location and a defined temporal sequence.

Similarly, where a platform repeatedly collects vertical profiles as it moves along a trajectory, such as a drifting mooring that takes profiles at regular intervals, the observations SHOULD be represented as a `trajectoryProfile` feature. Here, the profiles are successive observations made along the same trajectory, and their spatial and temporal relationships are integral to the observational feature. Representing them together preserves the trajectory and the sequence of profiles as a coherent observational record, rather than treating each profile as an unrelated sampling event.

The distinction is therefore not simply whether profiles were collected by the same platform or during the same deployment, but whether their spatial and temporal relationships define a single observational feature.

### 4.4 Points

### 4.4 Points

CF point data represent observations at scattered locations and times, with no implied relationship among the coordinate positions of individual observations. Each point feature contains a single data element. However, multiple point features may be represented together in a single dataset where they form a coherent collection.

For example, a point cloud, a set of measurements on an irregular spatial grid, or model output at scattered locations may appropriately be represented as a single dataset containing multiple point features. In these cases, the collection represents a meaningful spatial dataset or product.

The granularity of point datasets SHOULD reflect the nature and intended use of the data. Points that form part of a coherent spatial dataset or product SHOULD generally be represented together, rather than being split into separate data objects. Conversely, distinct datasets SHOULD NOT be combined solely because they contain point observations or share a provider, platform, observing programme or collection process.

```cdl
   dimensions:
      obs = 1234 ;

   variables:
      double time(obs) ;
          time:standard_name = “time” ;
          time:long_name = "time of measurement" ;
          time:units = "days since 1970-01-01" ;
          time:calendar = "proleptic_gregorian" ;
      float lon(obs) ;
          lon:standard_name = "longitude" ;
          lon:long_name = "longitude of the observation" ;
          lon:units = "degrees_east" ;
      float lat(obs) ;
          lat:standard_name = "latitude" ;
          lat:long_name = "latitude of the observation" ;
          lat:units = "degrees_north" ;
      float alt(obs) ;
          alt:long_name = "vertical distance above the surface" ;
          alt:standard_name = "height" ;
          alt:units = "m" ;
          alt:positive = "up" ;
          alt:axis = "Z" ;

      float humidity(obs) ;
          humidity:standard_name = "specific_humidity" ;
          humidity:coordinates = "time lat lon alt" ;
      float temp(obs) ;
          temp:standard_name = "air_temperature" ;
          temp:units = "Celsius" ;
          temp:coordinates = "time lat lon alt" ;

   attributes:
      :featureType = "point";
```

## 5. Summary

CF benefits from supporting multiple compliant ways to encode feature data. That flexibility should be retained. At the same time, representation choices are not equivalent with respect to usability.

Where multiple CF-compliant representations are available, data producers should generally prefer the representation that makes the structure of the data most explicit and easiest to work with. In many cases this will favour finer granularity, while still allowing more compact grouped representations where they provide clear practical advantages.