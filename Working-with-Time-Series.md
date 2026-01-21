# 1 Time Series

## 1.1 What is TimeSeries

A Time Series represents a business data element whose value may vary over specific periods in the past or future. The Time Series (TS) allows the system to store and retrieve the valid value of an attribute corresponding to a particular date or date range. Business data, such as Ratings, cash flow, and identifiers, change over a period whose history should be maintained as received by the vendor. This ensures that the historical data, current data, 
and future-effective data are managed accurately, enabling time-based processing of business rules, calculations, and reporting.

For example, the rating for IBM was "A+" last week and is "A++" this week; the coupon rate for a municipal bond is 5% this year and will be 7% next year. In GoldenSource Securities, time-series support controls the handling of incoming message data for selected tables and attributes (fields). It determines whether the message updates an existing record for an issue or creates a new record for the issue that applies to a specific time period

### 1.1.1 What's new?

Time Series configuration is stored in the XML Configuration Information. The configurations for normal and conditional TS are now combined into a single Configuration.

## 1.2 Types of Time Series

Time Series can be categorized into the following two types:

* Table Level Time Series:
* > It allows users to create a new entry in the Time Series Table as long as the associated time period is distinct from those of existing database records. Therefore, a new record is created for an issue if no record with a matching Start Date/Time value exists.
* > Tables containing Start Date/Time, End Date/Time, or Effective Date columns in their metadata are considered for table-level time series processing.
> For example: Tracking entire contract terms, where any field change (e.g., terms, parties) needs historical preservation.

* Field/Attribute level Time Series: It creates a new entry in the Time Series table only if:
* > There is no existing database record that matches the Start Date/Time
* > When a Time Series-enabled attribute changes
  For example: Coupon rate, credit rating, or price that changes over time.

## 1.3 Purpose
Securities supports Time Series (TS) for controlling how incoming historical and future message data is processed for selected tables and attributes.

Time Series feature determines whether an incoming message:
* Updates an existing record, or
* Creates a new record for a specific time period

This ensures accurate management of:
* historical data
* future-effective data
* Support for time-based processing of:
   * Business rules
   * Calculations
   * Reporting

Key principle:
* At any given time, only one valid value of an attribute can exist for a particular Time Series configuration. This guarantees data consistency and integrity in time-dependent processing.

1.4 Pre-requisities

Ensure that the following checks are enabled:

* Configuration to enable/apply time series defined in the XML should be available. 
* Tables for which you want to enable the time series must include the required date columns, such as Start Date/Time or Effective Date/Time. Time Series instructions apply only to tables that contain these columns.
* Start Date/Time or Effective Date/Time must exist in the incoming message related to the Time Series table.