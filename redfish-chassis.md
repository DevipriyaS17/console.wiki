# Redfish Chassis Resource

## Table of Contents

- [Category - Device-Specific](#category---device-specific)
- [Overview](#overview)
  - [Physical Chassis Information](#physical-chassis-information)
  - [Thermal Sensor Data](#thermal-sensor-data)
  - [Power Supply and Consumption](#power-supply-and-consumption)
  - [Fan Control and Monitoring](#fan-control-and-monitoring)
  - [Physical Security Settings](#physical-security-settings)
  - [Asset Tracking and Inventory](#asset-tracking-and-inventory)
  - [Environmental Monitoring](#environmental-monitoring)
  - [Chassis-Level Actions](#chassis-level-actions)
- [Implementation Details](#implementation-details)
  - [Core WS-Man Interface Mapping](#core-ws-man-interface-mapping)
    - [Physical Chassis Information (`CIM_Chassis`)](#physical-chassis-information-cim_chassis)
    - [Physical Frame and Packaging (`CIM_PhysicalFrame`, `CIM_PhysicalPackage`)](#physical-frame-and-packaging-cim_physicalframe-cim_physicalpackage)
    - [Power Management (`CIM_PowerManagementService`, `IPS_PowerManagementService`)](#power-management-cim_powermanagementservice-ips_powermanagementservice)
    - [Environmental Monitoring (`AMT_EnvironmentDetectionSettingData`)](#environmental-monitoring-amt_environmentdetectionsettingdata)
    - [Hardware Components (`CIM_PhysicalMemory`, `CIM_Processor`, `CIM_Chip`)](#hardware-components-cim_physicalmemory-cim_processor-cim_chip)
  - [Event and Sensor Data (`AMT_EVENT_DATA`)](#event-and-sensor-data-amt_event_data)
  - [Physical Security Features (`AMT_BootCapabilities`)](#physical-security-features-amt_bootcapabilities)
  - [Asset Tracking and Inventory](#asset-tracking-and-inventory-1)
  - [Data Aggregation Strategy](#data-aggregation-strategy)
  - [Error Handling and Availability](#error-handling-and-availability)
- [URIs - Supported](#uris---supported)
  - [GET /redfish/v1/Chassis - Chassis Collection Endpoint](#get-redfishv1chassis---chassis-collection-endpoint)
  - [GET /redfish/v1/Chassis/{device-guid} - Individual Chassis Endpoint](#get-redfishv1chassisdevice-guid---individual-chassis-endpoint)
  - [GET /redfish/v1/Chassis/{device-guid}/Power - Power Subsystem Endpoint](#get-redfishv1chassisdevice-guidpower---power-subsystem-endpoint)
  - [GET /redfish/v1/Chassis/{device-guid}/Thermal - Thermal Subsystem Endpoint](#get-redfishv1chassisdevice-guidthermal---thermal-subsystem-endpoint)
  - [POST /redfish/v1/Chassis/{device-guid}/Actions/Chassis.Reset - Chassis Actions](#post-redfishv1chassisdevice-guidactionschassisreset---chassis-actions)
  - [Error Responses](#error-responses)
- [URIs - Not Supported](#uris---not-supported)
- [URIs - To be Analysed](#uris---to-be-analysed)
- [Examples](#examples)
  - [Example 1: Getting Chassis Collection](#example-1-getting-chassis-collection)
  - [Example 2: Getting Individual Chassis Details](#example-2-getting-individual-chassis-details)
  - [Example 3: Getting Power Information](#example-3-getting-power-information)
  - [Example 4: Getting Thermal Information](#example-4-getting-thermal-information)
  - [Example 5: Performing Chassis Reset](#example-5-performing-chassis-reset)
  - [Example 6: Error Handling](#example-6-error-handling)
  - [Usage Patterns](#usage-patterns)
    - [Polling for Thermal Changes](#polling-for-thermal-changes)
    - [Automated Power Management](#automated-power-management)
    - [Inventory Collection](#inventory-collection)

## Category - Device-Specific

## Overview

The Chassis resource represents physical hardware inventory in the Redfish data model, providing comprehensive information about the physical chassis and environmental aspects of managed devices. This resource is device-specific and handles the aggregation of thermal, power, and physical security data from Intel Active Management Technology (AMT) enabled devices.

### Physical Chassis Information

- Physical chassis information mapping
- Chassis identification and asset information
- Physical form factor and enclosure details

### Thermal Sensor Data

- Thermal sensor data aggregation
- Temperature monitoring across chassis components
- Thermal threshold management and alerts

### Power Supply and Consumption

- Power supply and consumption metrics
- Power usage monitoring and reporting
- Power efficiency and capacity information

### Fan Control and Monitoring

- Fan control and monitoring
- Fan speed regulation and status
- Cooling system performance metrics

### Physical Security Settings

- Physical security settings
- Intrusion detection capabilities
- Chassis lock and tamper detection

### Asset Tracking and Inventory

- Asset tracking and inventory data
- Serial numbers and asset tags
- Hardware component inventory

### Environmental Monitoring

- Environmental monitoring capabilities
- Ambient temperature and humidity sensing
- Environmental threshold management

### Chassis-Level Actions

- Chassis-level actions and controls
- Physical reset capabilities
- Environmental control operations

## Implementation Details

The Redfish Chassis resource implementation leverages several WS-Man interfaces from the wsman-messages repository to aggregate physical hardware inventory and environmental data from Intel AMT enabled devices. The implementation maps Redfish chassis properties to underlying CIM and AMT WS-Man classes.

### Core WS-Man Interface Mapping

The following table shows the mapping between Redfish Chassis properties, their categories, and the corresponding CIM objects:


#### Physical Chassis Information (`CIM_Chassis`)
- **Class**: `CIM_Chassis` extends `CIM_PhysicalFrame`
- **Implementation**: Provides physical chassis identification, form factor, and asset information
- **Key Properties**:
  - `ChassisPackageType`: Maps to chassis form factors (Desktop, Tower, Laptop, Tablet, IoT Gateway, etc.)
  - `Manufacturer`, `Model`, `SerialNumber`: Hardware identification
  - `Tag`, `PartNumber`: Asset tracking information
  - `Version`, `VendorEquipmentType`: Hardware specifications

#### Physical Frame and Packaging (`CIM_PhysicalFrame`, `CIM_PhysicalPackage`)
- **Classes**:
  - `CIM_PhysicalFrame`: Physical enclosure properties
  - `CIM_PhysicalPackage`: Component packaging information
- **Implementation**: Handles physical dimensions, security, and packaging details
- **Key Properties**:
  - `Weight`, `Width`, `Depth`, `Height`: Physical dimensions
  - `SecurityBreach`, `LockPresent`, `IsLocked`: Physical security status
  - `AudibleAlarm`, `VisibleAlarm`: Security alert capabilities
  - `PackageType`: Component types (Power Supply, Fan, Sensor, Battery, etc.)

#### Power Management (`CIM_PowerManagementService`, `IPS_PowerManagementService`)
- **Classes**:
  - `CIM_PowerManagementService`: Standard power management operations
  - `IPS_PowerManagementService`: Intel-specific power management extensions
- **Implementation**: Manages power state control and monitoring
- **Key Features**:
  - `RequestPowerStateChange`: Power control operations (Power On, Power Off, Reset, etc.)
  - `OSPowerSavingState`: OS-level power saving states
  - `PowerManagementCapabilities`: Available power management features
  - `AssociatedPowerManagementService`: Power state associations

#### Environmental Monitoring (`AMT_EnvironmentDetectionSettingData`)
- **Class**: `AMT_EnvironmentDetectionSettingData`
- **Implementation**: Environmental detection and monitoring configuration
- **Key Properties**:
  - `DetectionAlgorithm`: Environment detection methods
  - `DetectionStrings`: Environment identification strings
  - `DetectionIPv6LocalPrefixes`: Network environment detection

#### Hardware Components (`CIM_PhysicalMemory`, `CIM_Processor`, `CIM_Chip`)
- **Classes**: Hardware component inventory classes
- **Implementation**: Provides detailed component information for chassis inventory
- **Key Features**:
  - Memory modules, processors, and chip-level components
  - Power status (`PoweredOn`) for components
  - Form factors and specifications
  - Manufacturer and version information

### Event and Sensor Data (`AMT_EVENT_DATA`)
- **Class**: `AMT_EVENT_DATA` structure for event log records
- **Implementation**: Sensor and event monitoring
- **Key Properties**:
  - `EventSensorType`: Type of sensor generating events
  - `SensorNumber`: Specific sensor identification
  - `EventType`, `EventSeverity`: Event classification
  - `Entity`, `EntityInstance`: Hardware entity information
  - `TimeStamp`: Event timing information

### Physical Security Features (`AMT_BootCapabilities`)
- **Class**: `AMT_BootCapabilities`
- **Implementation**: Physical security and access control capabilities
- **Key Features**:
  - `PowerButtonLock`: Power button access control
  - `ResetButtonLock`: Reset button security
  - `KeyboardLock`: Keyboard access control
  - `SleepButtonLock`: Sleep button security
  - Physical boot control capabilities

### Asset Tracking and Inventory
- **Multiple Classes**: `CIM_PhysicalElement` hierarchy
- **Implementation**: Comprehensive asset tracking system
- **Key Features**:
  - Serial numbers and part numbers
  - Manufacturer information and model identification
  - Version tracking and firmware details
  - FRU (Field Replaceable Unit) status
  - User tracking and asset management

### Data Aggregation Strategy

The Redfish Chassis implementation aggregates data from multiple WS-Man sources:

1. **Physical Structure**: `CIM_Chassis` → `CIM_PhysicalFrame` → `CIM_PhysicalElement`
2. **Power Systems**: `CIM_PowerManagementService` + `IPS_PowerManagementService`
3. **Environmental Data**: `AMT_EnvironmentDetectionSettingData` + `AMT_EVENT_DATA`
4. **Component Inventory**: `CIM_PhysicalMemory`, `CIM_Processor`, `CIM_Chip`
5. **Security Features**: `AMT_BootCapabilities` + `CIM_PhysicalFrame` security properties

### Error Handling and Availability

- WS-Man interface availability varies by AMT version and device capabilities
- Graceful degradation when specific interfaces are unavailable
- Event-based monitoring for real-time chassis status updates
- Retry mechanisms for transient WS-Man communication failures

## URIs - Supported

The Redfish Chassis resource implementation provides several endpoints for accessing and managing physical chassis information through the Intel DMT Console API. These endpoints follow the Redfish specification and map to underlying WS-Man interfaces.

### GET /redfish/v1/Chassis - Chassis Collection Endpoint

- **Description**: Retrieves a collection of chassis resources available in the system
- **Authentication**: Required (Bearer token or session-based)
- **Parameters**: None
- **WS-Man Operations**:
  - `CIM_Chassis.Enumerate()` - Discovers available chassis instances
  - `CIM_Chassis.Pull()` - Retrieves chassis collection data

**Response Structure:**
```json
{
  "@odata.type": "#ChassisCollection.ChassisCollection",
  "@odata.id": "/redfish/v1/Chassis",
  "Name": "Chassis Collection",
  "Members@odata.count": 1,
  "Members": [
    {
      "@odata.id": "/redfish/v1/Chassis/{device-guid}"
    }
  ]
}
```

### GET /redfish/v1/Chassis/{device-guid} - Individual Chassis Endpoint
- **Description**: Retrieves detailed information about a specific chassis
- **Authentication**: Required
- **Parameters**:
  - `device-guid` (path): The unique identifier of the device/chassis
- **WS-Man Operations**:
  - `CIM_Chassis.Get()` - Retrieves chassis physical properties
  - `CIM_PhysicalFrame.Get()` - Gets physical dimensions and security info
  - `CIM_PhysicalPackage.Get()` - Retrieves packaging information


| Name Property | Category | CIM Object |
|---------------|----------|------------|
| ChassisType | Physical | CIM_Chassis.ChassisPackageType |
| Manufacturer | Asset | CIM_Chassis.Manufacturer |
| Model | Asset | CIM_Chassis.Model |
| SerialNumber | Asset | CIM_Chassis.SerialNumber |
| PartNumber | Asset | CIM_Chassis.PartNumber |
| AssetTag | Asset | CIM_Chassis.Tag |
| SKU | Asset | CIM_Chassis.VendorEquipmentType |
| PowerState | Power | CIM_PowerManagementService.PowerState |
| IndicatorLED | Physical | CIM_PhysicalFrame.VisibleAlarm |
| LocationIndicatorActive | Physical | CIM_PhysicalFrame.AudibleAlarm |
| PhysicalSecurity.IntrusionSensor | Security | CIM_PhysicalFrame.SecurityBreach |
| PhysicalSecurity.IntrusionSensorNumber | Security | CIM_PhysicalFrame.SecurityBreachDescription |
| Status.State | Status | CIM_ManagedSystemElement.EnabledState |
| Status.Health | Status | CIM_ManagedSystemElement.HealthState |
| PowerConsumedWatts | Power | IPS_PowerManagementService.PowerConsumedWatts |
| EnvironmentalClass | Environmental | AMT_EnvironmentDetectionSettingData.DetectionAlgorithm |


**Response Structure:**
```json
{
  "@odata.type": "#Chassis.v1_14_0.Chassis",
  "@odata.id": "/redfish/v1/Chassis/{device-guid}",
  "Id": "{device-guid}",
  "Name": "Computer System Chassis",
  "ChassisType": "RackMount|Desktop|Laptop|Tablet|Other",
  "Manufacturer": "Intel Corporation",
  "Model": "AMT Enabled Device",
  "SerialNumber": "ABC123456789",
  "PartNumber": "PART-12345",
  "AssetTag": "ASSET-TAG-001",
  "Status": {
    "State": "Enabled",
    "Health": "OK"
  },
  "PhysicalSecurity": {
    "IntrusionSensorNumber": 1,
    "IntrusionSensor": "Normal"
  },
  "Power": {
    "@odata.id": "/redfish/v1/Chassis/{device-guid}/Power"
  },
  "Thermal": {
    "@odata.id": "/redfish/v1/Chassis/{device-guid}/Thermal"
  },
  "Links": {
    "ComputerSystems": [
      {
        "@odata.id": "/redfish/v1/Systems/{device-guid}"
      }
    ],
    "ManagedBy": [
      {
        "@odata.id": "/redfish/v1/Managers/{device-guid}"
      }
    ]
  },
  "Actions": {
    "#Chassis.Reset": {
      "target": "/redfish/v1/Chassis/{device-guid}/Actions/Chassis.Reset",
      "ResetType@Redfish.AllowableValues": [
        "PowerCycle"
      ]
    }
  }
}
```

### GET /redfish/v1/Chassis/{device-guid}/Power - Power Subsystem Endpoint
- **Description**: Retrieves power consumption and supply information for the chassis
- **Authentication**: Required
- **WS-Man Operations**:
  - `CIM_PowerManagementService.Get()` - Power management capabilities
  - `IPS_PowerManagementService.Get()` - Intel-specific power features
  - `CIM_AssociatedPowerManagementService.Pull()` - Power state associations

**Response Structure:**
```json
{
  "@odata.type": "#Power.v1_5_0.Power",
  "@odata.id": "/redfish/v1/Chassis/{device-guid}/Power",
  "Id": "Power",
  "Name": "Power",
  "PowerControl": [
    {
      "@odata.id": "/redfish/v1/Chassis/{device-guid}/Power#/PowerControl/0",
      "MemberId": "0",
      "Name": "System Power Control",
      "PowerConsumedWatts": 65,
      "PowerRequestedWatts": 100,
      "PowerAvailableWatts": 150,
      "PowerCapacityWatts": 200,
      "PowerAllocatedWatts": 100,
      "PowerMetrics": {
        "IntervalInMin": 1,
        "MinConsumedWatts": 45,
        "MaxConsumedWatts": 85,
        "AverageConsumedWatts": 65
      },
      "Status": {
        "State": "Enabled",
        "Health": "OK"
      }
    }
  ],
  "PowerSupplies": [
    {
      "@odata.id": "/redfish/v1/Chassis/{device-guid}/Power#/PowerSupplies/0",
      "MemberId": "0",
      "Name": "Power Supply 1",
      "Status": {
        "State": "Enabled",
        "Health": "OK"
      },
      "PowerCapacityWatts": 200,
      "PowerInputWatts": 70,
      "PowerOutputWatts": 65,
      "EfficiencyPercent": 92.8,
      "PowerSupplyType": "AC",
      "LineInputVoltageType": "AC120V"
    }
  ]
}
```

### GET /redfish/v1/Chassis/{device-guid}/Thermal - Thermal Subsystem Endpoint

- **Description**: Retrieves thermal sensor data and fan information for the chassis
- **Authentication**: Required
- **WS-Man Operations**:
  - `AMT_EVENT_DATA.Pull()` - Sensor event data with `EventSensorType` filtering
  - `CIM_PhysicalPackage.Pull()` - Physical components with `PackageType` = Fan/Sensor
  - `AMT_EnvironmentDetectionSettingData.Get()` - Environmental monitoring settings

**Response Structure:**
```json
{
  "@odata.type": "#Thermal.v1_6_0.Thermal",
  "@odata.id": "/redfish/v1/Chassis/{device-guid}/Thermal",
  "Id": "Thermal",
  "Name": "Thermal",
  "Temperatures": [
    {
      "@odata.id": "/redfish/v1/Chassis/{device-guid}/Thermal#/Temperatures/0",
      "MemberId": "0",
      "Name": "CPU Temperature",
      "SensorNumber": 1,
      "Status": {
        "State": "Enabled",
        "Health": "OK"
      },
      "ReadingCelsius": 45,
      "UpperThresholdNonCritical": 75,
      "UpperThresholdCritical": 85,
      "UpperThresholdFatal": 95,
      "LowerThresholdNonCritical": 5,
      "LowerThresholdCritical": 0,
      "PhysicalContext": "CPU",
      "RelatedItem": [
        {
          "@odata.id": "/redfish/v1/Systems/{device-guid}/Processors/CPU1"
        }
      ]
    }
  ],
  "Fans": [
    {
      "@odata.id": "/redfish/v1/Chassis/{device-guid}/Thermal#/Fans/0",
      "MemberId": "0",
      "Name": "System Fan 1",
      "Status": {
        "State": "Enabled",
        "Health": "OK"
      },
      "Reading": 2500,
      "ReadingUnits": "RPM",
      "MinReadingRange": 0,
      "MaxReadingRange": 5000,
      "PhysicalContext": "SystemBoard",
      "RelatedItem": [
        {
          "@odata.id": "/redfish/v1/Chassis/{device-guid}"
        }
      ]
    }
  ]
}
```

### POST /redfish/v1/Chassis/{device-guid}/Actions/Chassis.Reset - Chassis Actions
- **Description**: Performs chassis-level reset operations
- **Authentication**: Required
- **Request Body**:
```json
{
  "ResetType": "PowerCycle"
}
```
- **WS-Man Operations**:
  - `CIM_PowerManagementService.RequestPowerStateChange()` - Standard power operations
  - `IPS_PowerManagementService.RequestOSPowerSavingStateChange()` - OS power states

**Supported Reset Types:**
- `PowerCycle`: Power cycle the chassis
- `ForceRestart`: Force system restart

### Error Responses

All endpoints follow standard Redfish error response format:

```json
{
  "error": {
    "@Message.ExtendedInfo": [
      {
        "@odata.type": "#Message.v1_0_0.Message",
        "MessageId": "Base.1.4.ResourceNotFound",
        "Message": "The requested resource of type Chassis named '{device-guid}' was not found.",
        "MessageArgs": [
          "{device-guid}"
        ],
        "Severity": "Critical",
        "Resolution": "Provide a valid resource identifier and resubmit the request."
      }
    ]
  }
}
```

## URIs - Not Supported

## URIs - To be Analysed


## Examples

This section provides comprehensive examples of using the Redfish Chassis API endpoints, including sample requests, responses, and the underlying WS-Man message interactions.

### Example 1: Getting Chassis Collection

**HTTP Request:**
```http
GET /redfish/v1/Chassis HTTP/1.1
Host: console.example.com
Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...
Accept: application/json
```

**Underlying WS-Man Operations:**
```xml
<!-- 1. Enumerate chassis instances -->
<s:Envelope xmlns:s="http://www.w3.org/2003/05/soap-envelope"
            xmlns:a="http://schemas.xmlsoap.org/ws/2004/08/addressing"
            xmlns:w="http://schemas.dmtf.org/wbem/wsman/1/wsman.xsd">
  <s:Header>
    <a:Action>http://schemas.xmlsoap.org/ws/2004/09/enumeration/Enumerate</a:Action>
    <a:To>/wsman</a:To>
    <w:ResourceURI>http://schemas.dmtf.org/wbem/wscim/1/cim-schema/2/CIM_Chassis</w:ResourceURI>
    <a:MessageID>12345</a:MessageID>
    <w:OperationTimeout>PT60S</w:OperationTimeout>
  </s:Header>
  <s:Body>
    <Enumerate xmlns="http://schemas.xmlsoap.org/ws/2004/09/enumeration" />
  </s:Body>
</s:Envelope>

<!-- 2. Pull chassis data -->
<s:Envelope xmlns:s="http://www.w3.org/2003/05/soap-envelope"
            xmlns:a="http://schemas.xmlsoap.org/ws/2004/08/addressing"
            xmlns:w="http://schemas.dmtf.org/wbem/wsman/1/wsman.xsd">
  <s:Header>
    <a:Action>http://schemas.xmlsoap.org/ws/2004/09/enumeration/Pull</a:Action>
    <a:To>/wsman</a:To>
    <w:ResourceURI>http://schemas.dmtf.org/wbem/wscim/1/cim-schema/2/CIM_Chassis</w:ResourceURI>
    <a:MessageID>12346</a:MessageID>
    <w:OperationTimeout>PT60S</w:OperationTimeout>
  </s:Header>
  <s:Body>
    <Pull xmlns="http://schemas.xmlsoap.org/ws/2004/09/enumeration">
      <EnumerationContext>uuid:12345678-1234-1234-1234-123456789012</EnumerationContext>
      <MaxElements>999</MaxElements>
      <MaxCharacters>99999</MaxCharacters>
    </Pull>
  </s:Body>
</s:Envelope>
```

**HTTP Response:**
```json
{
  "@odata.type": "#ChassisCollection.ChassisCollection",
  "@odata.id": "/redfish/v1/Chassis",
  "Name": "Chassis Collection",
  "Members@odata.count": 2,
  "Members": [
    {
      "@odata.id": "/redfish/v1/Chassis/12345678-1234-1234-1234-123456789012"
    },
    {
      "@odata.id": "/redfish/v1/Chassis/87654321-4321-4321-4321-210987654321"
    }
  ]
}
```

### Example 2: Getting Individual Chassis Details

**HTTP Request:**
```http
GET /redfish/v1/Chassis/12345678-1234-1234-1234-123456789012 HTTP/1.1
Host: console.example.com
Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...
Accept: application/json
```

**Underlying WS-Man Operations:**
```xml
<!-- 1. Get CIM_Chassis properties -->
<s:Envelope xmlns:s="http://www.w3.org/2003/05/soap-envelope"
            xmlns:a="http://schemas.xmlsoap.org/ws/2004/08/addressing"
            xmlns:w="http://schemas.dmtf.org/wbem/wsman/1/wsman.xsd">
  <s:Header>
    <a:Action>http://schemas.xmlsoap.org/ws/2004/09/transfer/Get</a:Action>
    <a:To>/wsman</a:To>
    <w:ResourceURI>http://schemas.dmtf.org/wbem/wscim/1/cim-schema/2/CIM_Chassis</w:ResourceURI>
    <a:MessageID>12347</a:MessageID>
    <w:OperationTimeout>PT60S</w:OperationTimeout>
  </s:Header>
  <s:Body></s:Body>
</s:Envelope>

<!-- 2. Get CIM_PhysicalFrame for security properties -->
<s:Envelope xmlns:s="http://www.w3.org/2003/05/soap-envelope"
            xmlns:a="http://schemas.xmlsoap.org/ws/2004/08/addressing"
            xmlns:w="http://schemas.dmtf.org/wbem/wsman/1/wsman.xsd">
  <s:Header>
    <a:Action>http://schemas.xmlsoap.org/ws/2004/09/transfer/Get</a:Action>
    <a:To>/wsman</a:To>
    <w:ResourceURI>http://schemas.dmtf.org/wbem/wscim/1/cim-schema/2/CIM_PhysicalFrame</w:ResourceURI>
    <a:MessageID>12348</a:MessageID>
    <w:OperationTimeout>PT60S</w:OperationTimeout>
  </s:Header>
  <s:Body></s:Body>
</s:Envelope>
```

**HTTP Response:**
```json
{
  "@odata.type": "#Chassis.v1_14_0.Chassis",
  "@odata.id": "/redfish/v1/Chassis/12345678-1234-1234-1234-123456789012",
  "Id": "12345678-1234-1234-1234-123456789012",
  "Name": "Computer System Chassis",
  "ChassisType": "RackMount",
  "Manufacturer": "Intel Corporation",
  "Model": "AMT Enabled Server",
  "SerialNumber": "SN123456789",
  "PartNumber": "PN-CHASSIS-001",
  "AssetTag": "ASSET-TAG-001",
  "SKU": "16392",
  "IndicatorLED": "Off",
  "Status": {
    "State": "Enabled",
    "Health": "OK"
  },
  "PhysicalSecurity": {
    "IntrusionSensorNumber": 1,
    "IntrusionSensor": "Normal"
  },
  "Power": {
    "@odata.id": "/redfish/v1/Chassis/12345678-1234-1234-1234-123456789012/Power"
  },
  "Thermal": {
    "@odata.id": "/redfish/v1/Chassis/12345678-1234-1234-1234-123456789012/Thermal"
  },
  "Links": {
    "ComputerSystems": [
      {
        "@odata.id": "/redfish/v1/Systems/12345678-1234-1234-1234-123456789012"
      }
    ],
    "ManagedBy": [
      {
        "@odata.id": "/redfish/v1/Managers/12345678-1234-1234-1234-123456789012"
      }
    ]
  },
  "Actions": {
    "#Chassis.Reset": {
      "target": "/redfish/v1/Chassis/12345678-1234-1234-1234-123456789012/Actions/Chassis.Reset",
      "ResetType@Redfish.AllowableValues": [
        "PowerCycle"
      ]
    }
  },
  "Oem": {
    "Intel": {
      "@odata.type": "#Intel.v1_0_0.Intel",
      "FirmwareVersion": "15.0.25.1234",
      "AMTVersion": "15.0.25",
      "BuildNumber": "1234",
      "VendorID": "8086"
    }
  }
}
```

### Example 3: Getting Power Information

**HTTP Request:**
```http
GET /redfish/v1/Chassis/12345678-1234-1234-1234-123456789012/Power HTTP/1.1
Host: console.example.com
Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...
Accept: application/json
```

**Underlying WS-Man Operations:**
```xml
<!-- 1. Get CIM_PowerManagementService -->
<s:Envelope xmlns:s="http://www.w3.org/2003/05/soap-envelope"
            xmlns:a="http://schemas.xmlsoap.org/ws/2004/08/addressing"
            xmlns:w="http://schemas.dmtf.org/wbem/wsman/1/wsman.xsd">
  <s:Header>
    <a:Action>http://schemas.xmlsoap.org/ws/2004/09/transfer/Get</a:Action>
    <a:To>/wsman</a:To>
    <w:ResourceURI>http://schemas.dmtf.org/wbem/wscim/1/cim-schema/2/CIM_PowerManagementService</w:ResourceURI>
    <a:MessageID>12349</a:MessageID>
    <w:OperationTimeout>PT60S</w:OperationTimeout>
  </s:Header>
  <s:Body></s:Body>
</s:Envelope>

<!-- 2. Get IPS_PowerManagementService -->
<s:Envelope xmlns:s="http://www.w3.org/2003/05/soap-envelope"
            xmlns:a="http://schemas.xmlsoap.org/ws/2004/08/addressing"
            xmlns:w="http://schemas.dmtf.org/wbem/wsman/1/wsman.xsd">
  <s:Header>
    <a:Action>http://schemas.xmlsoap.org/ws/2004/09/transfer/Get</a:Action>
    <a:To>/wsman</a:To>
    <w:ResourceURI>http://intel.com/wbem/wscim/1/ips-schema/1/IPS_PowerManagementService</w:ResourceURI>
    <a:MessageID>12350</a:MessageID>
    <w:OperationTimeout>PT60S</w:OperationTimeout>
  </s:Header>
  <s:Body></s:Body>
</s:Envelope>
```

**HTTP Response:**
```json
{
  "@odata.type": "#Power.v1_5_0.Power",
  "@odata.id": "/redfish/v1/Chassis/12345678-1234-1234-1234-123456789012/Power",
  "Id": "Power",
  "Name": "Power",
  "PowerControl": [
    {
      "@odata.id": "/redfish/v1/Chassis/12345678-1234-1234-1234-123456789012/Power#/PowerControl/0",
      "MemberId": "0",
      "Name": "System Power Control",
      "PowerConsumedWatts": 85,
      "PowerRequestedWatts": 120,
      "PowerAvailableWatts": 200,
      "PowerCapacityWatts": 250,
      "PowerAllocatedWatts": 120,
      "PowerMetrics": {
        "IntervalInMin": 1,
        "MinConsumedWatts": 65,
        "MaxConsumedWatts": 105,
        "AverageConsumedWatts": 85
      },
      "PowerLimit": {
        "LimitInWatts": 200,
        "LimitException": "LogEventOnly"
      },
      "Status": {
        "State": "Enabled",
        "Health": "OK"
      },
      "RelatedItem": [
        {
          "@odata.id": "/redfish/v1/Systems/12345678-1234-1234-1234-123456789012"
        }
      ]
    }
  ],
  "PowerSupplies": [
    {
      "@odata.id": "/redfish/v1/Chassis/12345678-1234-1234-1234-123456789012/Power#/PowerSupplies/0",
      "MemberId": "0",
      "Name": "Power Supply 1",
      "Status": {
        "State": "Enabled",
        "Health": "OK"
      },
      "PowerCapacityWatts": 250,
      "PowerInputWatts": 95,
      "PowerOutputWatts": 85,
      "EfficiencyPercent": 89.5,
      "PowerSupplyType": "AC",
      "LineInputVoltageType": "AC120V",
      "LineInputVoltage": 120,
      "Manufacturer": "Intel",
      "Model": "PSU-250W-001",
      "SerialNumber": "PSU123456"
    }
  ]
}
```

### Example 4: Getting Thermal Information

**HTTP Request:**
```http
GET /redfish/v1/Chassis/12345678-1234-1234-1234-123456789012/Thermal HTTP/1.1
Host: console.example.com
Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...
Accept: application/json
```

**Underlying WS-Man Operations:**
```xml
<!-- 1. Enumerate AMT_EVENT_DATA for sensor events -->
<s:Envelope xmlns:s="http://www.w3.org/2003/05/soap-envelope"
            xmlns:a="http://schemas.xmlsoap.org/ws/2004/08/addressing"
            xmlns:w="http://schemas.dmtf.org/wbem/wsman/1/wsman.xsd">
  <s:Header>
    <a:Action>http://schemas.xmlsoap.org/ws/2004/09/enumeration/Enumerate</a:Action>
    <a:To>/wsman</a:To>
    <w:ResourceURI>http://intel.com/wbem/wscim/1/amt-schema/1/AMT_MessageLog</w:ResourceURI>
    <a:MessageID>12351</a:MessageID>
    <w:OperationTimeout>PT60S</w:OperationTimeout>
  </s:Header>
  <s:Body>
    <Enumerate xmlns="http://schemas.xmlsoap.org/ws/2004/09/enumeration" />
  </s:Body>
</s:Envelope>

<!-- 2. Get Environment Detection Settings -->
<s:Envelope xmlns:s="http://www.w3.org/2003/05/soap-envelope"
            xmlns:a="http://schemas.xmlsoap.org/ws/2004/08/addressing"
            xmlns:w="http://schemas.dmtf.org/wbem/wsman/1/wsman.xsd">
  <s:Header>
    <a:Action>http://schemas.xmlsoap.org/ws/2004/09/transfer/Get</a:Action>
    <a:To>/wsman</a:To>
    <w:ResourceURI>http://intel.com/wbem/wscim/1/amt-schema/1/AMT_EnvironmentDetectionSettingData</w:ResourceURI>
    <a:MessageID>12352</a:MessageID>
    <w:OperationTimeout>PT60S</w:OperationTimeout>
  </s:Header>
  <s:Body></s:Body>
</s:Envelope>
```

**HTTP Response:**
```json
{
  "@odata.type": "#Thermal.v1_6_0.Thermal",
  "@odata.id": "/redfish/v1/Chassis/12345678-1234-1234-1234-123456789012/Thermal",
  "Id": "Thermal",
  "Name": "Thermal",
  "Temperatures": [
    {
      "@odata.id": "/redfish/v1/Chassis/12345678-1234-1234-1234-123456789012/Thermal#/Temperatures/0",
      "MemberId": "0",
      "Name": "CPU Temperature",
      "SensorNumber": 1,
      "Status": {
        "State": "Enabled",
        "Health": "OK"
      },
      "ReadingCelsius": 52,
      "UpperThresholdNonCritical": 80,
      "UpperThresholdCritical": 90,
      "UpperThresholdFatal": 100,
      "LowerThresholdNonCritical": 5,
      "LowerThresholdCritical": 0,
      "MinReadingRangeTemp": -20,
      "MaxReadingRangeTemp": 120,
      "PhysicalContext": "CPU",
      "RelatedItem": [
        {
          "@odata.id": "/redfish/v1/Systems/12345678-1234-1234-1234-123456789012/Processors/CPU1"
        }
      ]
    },
    {
      "@odata.id": "/redfish/v1/Chassis/12345678-1234-1234-1234-123456789012/Thermal#/Temperatures/1",
      "MemberId": "1",
      "Name": "System Board Temperature",
      "SensorNumber": 2,
      "Status": {
        "State": "Enabled",
        "Health": "OK"
      },
      "ReadingCelsius": 35,
      "UpperThresholdNonCritical": 70,
      "UpperThresholdCritical": 80,
      "UpperThresholdFatal": 90,
      "PhysicalContext": "SystemBoard"
    }
  ],
  "Fans": [
    {
      "@odata.id": "/redfish/v1/Chassis/12345678-1234-1234-1234-123456789012/Thermal#/Fans/0",
      "MemberId": "0",
      "Name": "System Fan 1",
      "Status": {
        "State": "Enabled",
        "Health": "OK"
      },
      "Reading": 2750,
      "ReadingUnits": "RPM",
      "MinReadingRange": 500,
      "MaxReadingRange": 6000,
      "LowerThresholdNonCritical": 1000,
      "LowerThresholdCritical": 500,
      "UpperThresholdNonCritical": 5500,
      "UpperThresholdCritical": 6000,
      "PhysicalContext": "SystemBoard",
      "RelatedItem": [
        {
          "@odata.id": "/redfish/v1/Chassis/12345678-1234-1234-1234-123456789012"
        }
      ]
    }
  ]
}
```

### Example 5: Performing Chassis Reset

**HTTP Request:**
```http
POST /redfish/v1/Chassis/12345678-1234-1234-1234-123456789012/Actions/Chassis.Reset HTTP/1.1
Host: console.example.com
Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...
Content-Type: application/json
Content-Length: 29

{
  "ResetType": "PowerCycle"
}
```

**Underlying WS-Man Operation:**
```xml
<!-- CIM_PowerManagementService.RequestPowerStateChange -->
<s:Envelope xmlns:s="http://www.w3.org/2003/05/soap-envelope"
            xmlns:a="http://schemas.xmlsoap.org/ws/2004/08/addressing"
            xmlns:w="http://schemas.dmtf.org/wbem/wsman/1/wsman.xsd">
  <s:Header>
    <a:Action>http://schemas.dmtf.org/wbem/wscim/1/cim-schema/2/CIM_PowerManagementService/RequestPowerStateChange</a:Action>
    <a:To>/wsman</a:To>
    <w:ResourceURI>http://schemas.dmtf.org/wbem/wscim/1/cim-schema/2/CIM_PowerManagementService</w:ResourceURI>
    <a:MessageID>12353</a:MessageID>
    <w:OperationTimeout>PT60S</w:OperationTimeout>
  </s:Header>
  <s:Body>
    <h:RequestPowerStateChange_INPUT xmlns:h="http://schemas.dmtf.org/wbem/wscim/1/cim-schema/2/CIM_PowerManagementService">
      <h:PowerState>5</h:PowerState>
      <h:ManagedElement>
        <Address xmlns="http://schemas.xmlsoap.org/ws/2004/08/addressing">http://schemas.xmlsoap.org/ws/2004/08/addressing</Address>
        <ReferenceParameters xmlns="http://schemas.xmlsoap.org/ws/2004/08/addressing">
          <ResourceURI xmlns="http://schemas.dmtf.org/wbem/wsman/1/wsman.xsd">http://schemas.dmtf.org/wbem/wscim/1/cim-schema/2/CIM_ComputerSystem</ResourceURI>
          <SelectorSet xmlns="http://schemas.dmtf.org/wbem/wsman/1/wsman.xsd">
            <Selector Name="CreationClassName">CIM_ComputerSystem</Selector>
            <Selector Name="Name">ManagedSystem</Selector>
          </SelectorSet>
        </ReferenceParameters>
      </h:ManagedElement>
    </h:RequestPowerStateChange_INPUT>
  </s:Body>
</s:Envelope>
```

**HTTP Response:**
```json
{
  "@odata.type": "#Message.v1_0_0.Message",
  "Id": "PowerCycle",
  "MessageId": "Base.1.4.Success",
  "Message": "Successfully Completed Request",
  "MessageArgs": [],
  "Severity": "OK",
  "Resolution": "None"
}
```

### Example 6: Error Handling

**HTTP Request (Invalid Device GUID):**
```http
GET /redfish/v1/Chassis/invalid-guid HTTP/1.1
Host: console.example.com
Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...
Accept: application/json
```

**HTTP Response (404 Not Found):**
```json
{
  "error": {
    "@Message.ExtendedInfo": [
      {
        "@odata.type": "#Message.v1_0_0.Message",
        "MessageId": "Base.1.4.ResourceNotFound",
        "Message": "The requested resource of type Chassis named 'invalid-guid' was not found.",
        "MessageArgs": [
          "invalid-guid"
        ],
        "Severity": "Critical",
        "Resolution": "Provide a valid resource identifier and resubmit the request."
      }
    ]
  }
}
```

### Usage Patterns

#### Polling for Thermal Changes
```bash
# Monitor thermal status every 30 seconds
while true; do
  curl -H "Authorization: Bearer $TOKEN" \
       "https://console.example.com/redfish/v1/Chassis/$DEVICE_ID/Thermal" | \
       jq '.Temperatures[0].ReadingCelsius'
  sleep 30
done
```

#### Automated Power Management
```bash
# Power cycle if temperature exceeds threshold
TEMP=$(curl -s -H "Authorization: Bearer $TOKEN" \
            "https://console.example.com/redfish/v1/Chassis/$DEVICE_ID/Thermal" | \
            jq '.Temperatures[0].ReadingCelsius')

if [ $TEMP -gt 85 ]; then
  curl -X POST -H "Authorization: Bearer $TOKEN" \
       -H "Content-Type: application/json" \
       -d '{"ResetType": "PowerCycle"}' \
       "https://console.example.com/redfish/v1/Chassis/$DEVICE_ID/Actions/Chassis.Reset"
fi
```

#### Inventory Collection
```bash
# Collect chassis inventory data
curl -H "Authorization: Bearer $TOKEN" \
     "https://console.example.com/redfish/v1/Chassis/$DEVICE_ID" | \
     jq '{
       id: .Id,
       type: .ChassisType,
       manufacturer: .Manufacturer,
       model: .Model,
       serial: .SerialNumber,
       asset_tag: .AssetTag
     }'
```

