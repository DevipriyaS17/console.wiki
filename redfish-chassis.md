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
  - [System Control and Management](#system-control-and-management)
  - [Logging and Diagnostics](#logging-and-diagnostics)
  - [Network and Connectivity](#network-and-connectivity)
  - [Memory and Storage Components](#memory-and-storage-components)
  - [Chassis-Level Actions](#chassis-level-actions)
- [URIs - Supported](#uris---supported)
- [URIs - Not Supported](#uris---not-supported)
- [URIs - To be Analysed](#uris---to-be-analysed)
  - [GET /redfish/v1/Chassis - Chassis Collection Endpoint](#get-redfishv1chassis---chassis-collection-endpoint)
  - [GET /redfish/v1/Chassis/{device-guid} - Individual Chassis Endpoint](#get-redfishv1chassisdevice-guid---individual-chassis-endpoint)
  - [GET /redfish/v1/Chassis/{device-guid}/Power - Power Subsystem Endpoint](#get-redfishv1chassisdevice-guidpower---power-subsystem-endpoint)
  - [GET /redfish/v1/Chassis/{device-guid}/Thermal - Thermal Subsystem Endpoint](#get-redfishv1chassisdevice-guidthermal---thermal-subsystem-endpoint)
  - [GET /redfish/v1/Chassis/{device-guid}/Assembly - Assembly Endpoint](#get-redfishv1chassisdevice-guidassembly---assembly-endpoint)
  - [GET /redfish/v1/Chassis/{device-guid}/Certificates - Certificates Collection Endpoint](#get-redfishv1chassisdevice-guidcertificates---certificates-collection-endpoint)
  - [GET /redfish/v1/Chassis/{device-guid}/Controls - Controls Collection Endpoint](#get-redfishv1chassisdevice-guidcontrols---controls-collection-endpoint)
  - [GET /redfish/v1/Chassis/{device-guid}/Drives - Drives Collection Endpoint](#get-redfishv1chassisdevice-guiddrives---drives-collection-endpoint)
  - [GET /redfish/v1/Chassis/{device-guid}/EnvironmentMetrics - Environment Metrics Endpoint](#get-redfishv1chassisdevice-guidenvironmentmetrics---environment-metrics-endpoint)
  - [GET /redfish/v1/Chassis/{device-guid}/FabricAdapters - Fabric Adapters Collection Endpoint](#get-redfishv1chassisdevice-guidfabricadapters---fabric-adapters-collection-endpoint)
  - [GET /redfish/v1/Chassis/{device-guid}/LogServices - Log Services Collection Endpoint](#get-redfishv1chassisdevice-guidlogservices---log-services-collection-endpoint)
  - [GET /redfish/v1/Chassis/{device-guid}/Memory - Memory Collection Endpoint](#get-redfishv1chassisdevice-guidmemory---memory-collection-endpoint)
  - [GET /redfish/v1/Chassis/{device-guid}/NetworkAdapters - Network Adapters Collection Endpoint](#get-redfishv1chassisdevice-guidnetworkadapters---network-adapters-collection-endpoint)
  - [GET /redfish/v1/Chassis/{device-guid}/PCIeDevices - PCIe Devices Collection Endpoint](#get-redfishv1chassisdevice-guidpciedevices---pcie-devices-collection-endpoint)
  - [GET /redfish/v1/Chassis/{device-guid}/PowerSubsystem - Power Subsystem Endpoint](#get-redfishv1chassisdevice-guidpowersubsystem---power-subsystem-endpoint)
  - [GET /redfish/v1/Chassis/{device-guid}/Sensors - Sensors Collection Endpoint](#get-redfishv1chassisdevice-guidsensors---sensors-collection-endpoint)
  - [GET /redfish/v1/Chassis/{device-guid}/ThermalSubsystem - Thermal Subsystem Endpoint](#get-redfishv1chassisdevice-guidthermalsubsystem---thermal-subsystem-endpoint)
  - [POST /redfish/v1/Chassis/{device-guid}/Actions/Chassis.Reset - Chassis Actions](#post-redfishv1chassisdevice-guidactionschassisreset---chassis-actions)
  - [Error Responses](#error-responses)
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
- Assembly and component inventory management through Assembly endpoint
- Physical component relationships and hierarchy
- Certificate-based device identity and attestation via Certificates collection

### Thermal Sensor Data

- Thermal sensor data aggregation
- Temperature monitoring across chassis components
- Thermal threshold management and alerts
- Modern thermal subsystem monitoring with enhanced capabilities via ThermalSubsystem endpoint
- Real-time thermal metrics and environmental data collection
- Comprehensive sensor collection and monitoring through Sensors endpoint

### Power Supply and Consumption

- Power supply and consumption metrics via Power endpoint
- Power usage monitoring and reporting
- Power efficiency and capacity information
- Advanced power subsystem management with redundancy support through PowerSubsystem endpoint
- Power allocation and budgeting capabilities

### Fan Control and Monitoring

- Fan control and monitoring
- Fan speed regulation and status
- Cooling system performance metrics
- Fan redundancy and thermal control management

### Physical Security Settings

- Physical security settings
- Intrusion detection capabilities
- Chassis lock and tamper detection
- Certificate-based device identity and attestation through Certificates collection
- Secure boot and hardware security features

### Asset Tracking and Inventory

- Asset tracking and inventory data
- Serial numbers and asset tags
- Hardware component inventory through Assembly endpoint
- Drive and storage device enumeration via Drives collection
- Physical assembly and sub-component tracking

### Environmental Monitoring

- Environmental monitoring capabilities
- Ambient temperature and humidity sensing
- Environmental threshold management
- Comprehensive sensor collection and monitoring through Sensors endpoint
- Environmental metrics aggregation and reporting via EnvironmentMetrics endpoint

### System Control and Management

- Controllable chassis elements (fans, LEDs, power buttons) via Controls collection
- Physical control mechanisms and automation
- Boot control capabilities and security settings
- Control parameter ranges and operational modes

### Logging and Diagnostics

- System and security log collection through LogServices endpoint
- Event logging and audit trail management
- Log retention policies and remote forwarding
- Chassis-level diagnostic capabilities

### Network and Connectivity

- Network adapter inventory and management via NetworkAdapters collection
- Fabric adapter connectivity and status monitoring through FabricAdapters endpoint
- Network interface configuration and statistics
- High-speed interconnect management (InfiniBand, Ethernet, Fibre Channel)
- Network topology discovery and mapping

### Memory and Storage Components

- Memory module inventory and health monitoring through Memory collection
- Memory configuration and capacity reporting
- DIMM-level error detection and reporting
- PCIe device enumeration and management via PCIeDevices collection
- Expansion card inventory and status
- Storage device integration and monitoring through Drives collection

### Chassis-Level Actions

- Chassis-level actions and controls
- Physical reset capabilities
- Environmental control operations
- Power management and system lifecycle operations

## URIs - Supported

The Redfish Chassis resource implementation provides several endpoints for accessing and managing physical chassis information through the Intel DMT Console API. These endpoints follow the Redfish specification and map to underlying WS-Man interfaces from the wsman-messages repository to aggregate physical hardware inventory and environmental data from Intel AMT enabled devices.

**Implementation Overview:**
- WS-Man interface availability varies by AMT version and device capabilities
- Graceful degradation when specific interfaces are unavailable
- Event-based monitoring for real-time chassis status updates
- Retry mechanisms for transient WS-Man communication failures

**To Be Added:** The following section will be updated to document and analyze URIs listed under "To be Analysed" once their implementation details and support status are reviewed.

## URIs - Not Supported

**To Be Added:** This section will document Redfish Chassis URIs that are not supported by the current implementation. Please update with a list and brief description of unsupported endpoints as they are identified.

## URIs - To Be Analysed

### GET /redfish/v1/Chassis - Chassis Collection Endpoint

- **Description**: Retrieves a collection of chassis resources available in the system
- **Authentication**: Required (Bearer token or session-based)
- **Parameters**: None
- **WS-Man Operations**:
  - `CIM_Chassis.Enumerate()` - Discovers available chassis instances
  - `CIM_Chassis.Pull()` - Retrieves chassis collection data

| Property Name | Category | CIM Object |
|:--------------|:---------|:-----------|
| @odata.type | Metadata | Collection Type Identifier |
| @odata.id | Metadata | Collection Resource URI |
| Name | Collection | Static Collection Name |
| Members@odata.count | Collection | CIM_Chassis.Enumerate() Result Count |
| Members[@odata.id] | Collection | CIM_Chassis Instance References |

**Implementation Details:**
- Uses `CIM_Chassis` class to enumerate all available chassis instances
- Aggregates data from multiple WS-Man sources for comprehensive chassis inventory
- Graceful handling when chassis enumeration fails or returns no results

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
|:--------------|:---------|:-----------|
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

**Implementation Details:**
- **Physical Chassis Information**: Uses `CIM_Chassis` extending `CIM_PhysicalFrame` for chassis identification, form factor, and asset information
- **Asset Tracking**: Leverages `CIM_PhysicalElement` hierarchy for comprehensive asset management including serial numbers, part numbers, and FRU status
- **Physical Security**: Integrates `AMT_BootCapabilities` for power button locks, reset button security, and physical access control
- **Data Aggregation**: Combines multiple WS-Man sources: `CIM_Chassis` → `CIM_PhysicalFrame` → `CIM_PhysicalElement` for complete chassis information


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

| Property Name | Category | CIM Object |
|:--------------|:---------|:-----------|
| PowerConsumedWatts | Power | IPS_PowerManagementService.PowerConsumedWatts |
| PowerRequestedWatts | Power | CIM_PowerManagementService.RequestedPowerState |
| PowerAvailableWatts | Power | CIM_PowerManagementService.AvailableRequestedPowerStates |
| PowerCapacityWatts | Power | CIM_PowerSupply.MaxPowerOutput |
| PowerAllocatedWatts | Power | CIM_PowerManagementService.PowerAllocationState |
| PowerMetrics.MinConsumedWatts | Metrics | IPS_PowerManagementService.MinPowerConsumption |
| PowerMetrics.MaxConsumedWatts | Metrics | IPS_PowerManagementService.MaxPowerConsumption |
| PowerMetrics.AverageConsumedWatts | Metrics | IPS_PowerManagementService.AveragePowerConsumption |
| PowerSupplies.PowerInputWatts | Supply | CIM_PowerSupply.InputPower |
| PowerSupplies.PowerOutputWatts | Supply | CIM_PowerSupply.OutputPower |
| PowerSupplies.EfficiencyPercent | Supply | CIM_PowerSupply.Efficiency |
| PowerSupplies.PowerSupplyType | Supply | CIM_PowerSupply.PowerSupplyType |
| PowerSupplies.LineInputVoltageType | Supply | CIM_PowerSupply.InputVoltage |
| Status.State | Status | CIM_ManagedSystemElement.EnabledState |
| Status.Health | Status | CIM_ManagedSystemElement.HealthState |

**Implementation Details:**
- **Power Management**: Combines `CIM_PowerManagementService` for standard power operations with `IPS_PowerManagementService` for Intel-specific extensions
- **Power Control Operations**: Supports `RequestPowerStateChange` for Power On, Power Off, Reset operations
- **Power State Monitoring**: Provides OS-level power saving states and power management capabilities
- **Power Associations**: Uses `AssociatedPowerManagementService` for power state relationships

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

| Property Name | Category | CIM Object |
|:--------------|:---------|:-----------|
| Temperatures.Name | Sensor | AMT_EVENT_DATA.EventSensorType |
| Temperatures.SensorNumber | Sensor | AMT_EVENT_DATA.SensorNumber |
| Temperatures.ReadingCelsius | Sensor | AMT_EVENT_DATA.EventData |
| Temperatures.UpperThresholdNonCritical | Threshold | AMT_EVENT_DATA.EventData |
| Temperatures.UpperThresholdCritical | Threshold | AMT_EVENT_DATA.EventData |
| Temperatures.UpperThresholdFatal | Threshold | AMT_EVENT_DATA.EventData |
| Temperatures.LowerThresholdNonCritical | Threshold | AMT_EVENT_DATA.EventData |
| Temperatures.LowerThresholdCritical | Threshold | AMT_EVENT_DATA.EventData |
| Temperatures.PhysicalContext | Physical | CIM_PhysicalPackage.PackageType |
| Fans.Name | Fan | CIM_PhysicalPackage.Name |
| Fans.Reading | Fan | CIM_Fan.DesiredSpeed |
| Fans.ReadingUnits | Fan | CIM_Fan.SpeedUnits |
| Fans.MinReadingRange | Fan | CIM_Fan.MinSpeed |
| Fans.MaxReadingRange | Fan | CIM_Fan.MaxSpeed |
| Fans.PhysicalContext | Physical | CIM_PhysicalPackage.PackageType |
| Status.State | Status | CIM_ManagedSystemElement.EnabledState |
| Status.Health | Status | CIM_ManagedSystemElement.HealthState |

**Implementation Details:**
- **Event and Sensor Data**: Uses `AMT_EVENT_DATA` structure for sensor event monitoring with properties like `EventSensorType`, `SensorNumber`, and event classification
- **Environmental Monitoring**: Leverages `AMT_EnvironmentDetectionSettingData` for environmental detection methods and monitoring configuration
- **Physical Components**: Filters `CIM_PhysicalPackage` components by `PackageType` to identify Fan and Sensor components
- **Hardware Component Integration**: Provides detailed component information including memory modules, processors, and chip-level components with power status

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

### GET /redfish/v1/Chassis/{device-guid}/Assembly - Assembly Endpoint

- **Description**: Retrieves assembly information and component details for the chassis
- **Authentication**: Required
- **Parameters**:
  - `device-guid` (path): The unique identifier of the device/chassis
- **WS-Man Operations**:
  - `CIM_PhysicalElement.Enumerate()` - Retrieves physical components
  - `CIM_Realizes.Pull()` - Gets physical-to-logical relationships
  - `CIM_PhysicalComponent.Get()` - Individual component details

| Property Name | Category | CIM Object |
|:--------------|:---------|:-----------|
| Assemblies.Name | Assembly | CIM_PhysicalElement.Name |
| Assemblies.Description | Assembly | CIM_PhysicalElement.Description |
| Assemblies.Model | Assembly | CIM_PhysicalElement.Model |
| Assemblies.PartNumber | Assembly | CIM_PhysicalElement.PartNumber |
| Assemblies.SerialNumber | Assembly | CIM_PhysicalElement.SerialNumber |
| Assemblies.Manufacturer | Assembly | CIM_PhysicalElement.Manufacturer |
| Assemblies.Version | Assembly | CIM_PhysicalElement.Version |
| Assemblies.SKU | Assembly | CIM_PhysicalElement.VendorEquipmentType |
| Assemblies.SparePartNumber | Assembly | CIM_PhysicalElement.OtherIdentifyingInfo |
| Assemblies.PhysicalContext | Physical | CIM_PhysicalElement.ElementName |
| Assemblies.BinaryDataURI | Binary | CIM_SoftwareElement.SoftwareElementID |
| Status.State | Status | CIM_ManagedSystemElement.EnabledState |
| Status.Health | Status | CIM_ManagedSystemElement.HealthState |

**Implementation Details:**
- **Physical Components**: Uses `CIM_PhysicalElement` hierarchy to enumerate all physical components within the chassis
- **Component Relationships**: Leverages `CIM_Realizes` associations to map physical components to logical elements
- **Assembly Hierarchy**: Provides detailed component information including sub-assemblies and replaceable units
- **Binary Data**: References to component firmware, documentation, or configuration data through `CIM_SoftwareElement`

**Response Structure:**
```json
{
  "@odata.type": "#Assembly.v1_2_0.Assembly",
  "@odata.id": "/redfish/v1/Chassis/{device-guid}/Assembly",
  "Id": "Assembly",
  "Name": "Chassis Assembly",
  "Assemblies": [
    {
      "@odata.id": "/redfish/v1/Chassis/{device-guid}/Assembly#/Assemblies/0",
      "MemberId": "0",
      "Name": "System Board",
      "Description": "Main system board assembly",
      "Model": "SystemBoard-001",
      "PartNumber": "PN-SB-12345",
      "SerialNumber": "SB123456789",
      "Manufacturer": "Intel Corporation",
      "Version": "1.0",
      "SKU": "16392",
      "PhysicalContext": "SystemBoard",
      "Status": {
        "State": "Enabled",
        "Health": "OK"
      }
    }
  ]
}
```

### GET /redfish/v1/Chassis/{device-guid}/Certificates - Certificates Collection Endpoint

- **Description**: Retrieves a collection of certificates for device identity and attestation
- **Authentication**: Required
- **Parameters**:
  - `device-guid` (path): The unique identifier of the device/chassis
- **WS-Man Operations**:
  - `AMT_X509Certificate.Enumerate()` - Retrieves X.509 certificates
  - `AMT_TLSCredentialContext.Pull()` - Gets TLS credential associations
  - `AMT_KeyManagementService.Get()` - Key management information

| Property Name | Category | CIM Object |
|:--------------|:---------|:-----------|
| Members[@odata.id] | Collection | AMT_X509Certificate Instance References |
| Members@odata.count | Collection | AMT_X509Certificate.Enumerate() Result Count |
| Certificate.CertificateString | Certificate | AMT_X509Certificate.X509Certificate |
| Certificate.CertificateType | Certificate | AMT_X509Certificate.TrustedRootCertficate |
| Certificate.Issuer.CommonName | Certificate | AMT_X509Certificate.Issuer |
| Certificate.Subject.CommonName | Certificate | AMT_X509Certificate.Subject |
| Certificate.ValidNotBefore | Certificate | AMT_X509Certificate.NotBefore |
| Certificate.ValidNotAfter | Certificate | AMT_X509Certificate.NotAfter |
| Certificate.KeyUsage | Certificate | AMT_X509Certificate.KeyUsage |
| Certificate.Fingerprint | Certificate | AMT_X509Certificate.Fingerprint |
| Certificate.SerialNumber | Certificate | AMT_X509Certificate.SerialNumber |
| Status.State | Status | CIM_ManagedSystemElement.EnabledState |
| Status.Health | Status | CIM_ManagedSystemElement.HealthState |

**Implementation Details:**
- **Certificate Management**: Uses `AMT_X509Certificate` class to access device certificates for identity and attestation
- **TLS Context**: Leverages `AMT_TLSCredentialContext` for TLS certificate associations and usage context
- **Key Management**: Integrates with `AMT_KeyManagementService` for certificate lifecycle management
- **Certificate Validation**: Provides certificate chain validation and trust store management

**Response Structure:**
```json
{
  "@odata.type": "#CertificateCollection.CertificateCollection",
  "@odata.id": "/redfish/v1/Chassis/{device-guid}/Certificates",
  "Name": "Certificate Collection",
  "Members@odata.count": 2,
  "Members": [
    {
      "@odata.id": "/redfish/v1/Chassis/{device-guid}/Certificates/1"
    },
    {
      "@odata.id": "/redfish/v1/Chassis/{device-guid}/Certificates/2"
    }
  ]
}
```

### GET /redfish/v1/Chassis/{device-guid}/Controls - Controls Collection Endpoint

- **Description**: Retrieves a collection of controls located in the chassis for managing system behavior
- **Authentication**: Required
- **Parameters**:
  - `device-guid` (path): The unique identifier of the device/chassis
- **WS-Man Operations**:
  - `CIM_PhysicalElement.Enumerate()` - Retrieves controllable physical elements
  - `AMT_BootCapabilities.Get()` - Boot control capabilities
  - `CIM_PowerManagementService.Get()` - Power control capabilities

| Property Name | Category | CIM Object |
|:--------------|:---------|:-----------|
| Members[@odata.id] | Collection | CIM_PhysicalElement Instance References |
| Members@odata.count | Collection | CIM_PhysicalElement.Enumerate() Result Count |
| Control.Name | Control | CIM_PhysicalElement.Name |
| Control.ControlType | Control | CIM_PhysicalElement.ElementName |
| Control.PhysicalContext | Physical | CIM_PhysicalElement.PackageType |
| Control.SetPoint | Control | CIM_ControlledBy.SetPoint |
| Control.SettingRangeMin | Control | CIM_ControlledBy.MinValue |
| Control.SettingRangeMax | Control | CIM_ControlledBy.MaxValue |
| Control.AllowableNumericValues | Control | CIM_ControlledBy.AllowableValues |
| Control.ControlMode | Control | CIM_ControlledBy.ControlMode |
| Control.SetPointAccuracy | Control | CIM_ControlledBy.Accuracy |
| Control.DeadBand | Control | CIM_ControlledBy.DeadBand |
| Status.State | Status | CIM_ManagedSystemElement.EnabledState |
| Status.Health | Status | CIM_ManagedSystemElement.HealthState |

**Implementation Details:**
- **Physical Controls**: Uses `CIM_PhysicalElement` hierarchy to identify controllable chassis elements like fans, LEDs, and power buttons
- **Boot Controls**: Leverages `AMT_BootCapabilities` for boot-related controls including power button locks and boot options
- **Control Associations**: Uses `CIM_ControlledBy` associations to map controls to their controllable elements
- **Control Parameters**: Provides control ranges, set points, and operational modes for each controllable element

**Response Structure:**
```json
{
  "@odata.type": "#ControlCollection.ControlCollection",
  "@odata.id": "/redfish/v1/Chassis/{device-guid}/Controls",
  "Name": "Controls Collection",
  "Members@odata.count": 3,
  "Members": [
    {
      "@odata.id": "/redfish/v1/Chassis/{device-guid}/Controls/FanControl1"
    },
    {
      "@odata.id": "/redfish/v1/Chassis/{device-guid}/Controls/LEDControl1"
    },
    {
      "@odata.id": "/redfish/v1/Chassis/{device-guid}/Controls/PowerButton"
    }
  ]
}
```

### GET /redfish/v1/Chassis/{device-guid}/Drives - Drives Collection Endpoint

- **Description**: Retrieves a collection of drives within the chassis
- **Authentication**: Required
- **Parameters**:
  - `device-guid` (path): The unique identifier of the device/chassis
- **WS-Man Operations**:
  - `CIM_DiskDrive.Enumerate()` - Retrieves physical disk drives
  - `CIM_StorageExtent.Pull()` - Gets storage extent information
  - `CIM_SystemDevice.Pull()` - Device associations with the system

| Property Name | Category | CIM Object |
|:--------------|:---------|:-----------|
| Members[@odata.id] | Collection | CIM_DiskDrive Instance References |
| Members@odata.count | Collection | CIM_DiskDrive.Enumerate() Result Count |
| Drive.Name | Drive | CIM_DiskDrive.Name |
| Drive.Model | Drive | CIM_DiskDrive.Model |
| Drive.SerialNumber | Drive | CIM_DiskDrive.SerialNumber |
| Drive.Manufacturer | Drive | CIM_DiskDrive.Manufacturer |
| Drive.Revision | Drive | CIM_DiskDrive.Revision |
| Drive.CapacityBytes | Drive | CIM_DiskDrive.Capacity |
| Drive.Protocol | Drive | CIM_DiskDrive.InterfaceType |
| Drive.MediaType | Drive | CIM_DiskDrive.MediaType |
| Drive.RotationSpeedRPM | Drive | CIM_DiskDrive.MaxMediaSize |
| Drive.BlockSizeBytes | Drive | CIM_DiskDrive.DefaultBlockSize |
| Drive.FailurePredicted | Drive | CIM_DiskDrive.ErrorMethodology |
| Drive.Location.PartLocation.ServiceLabel | Physical | CIM_PhysicalElement.ElementName |
| Status.State | Status | CIM_ManagedSystemElement.EnabledState |
| Status.Health | Status | CIM_ManagedSystemElement.HealthState |

**Implementation Details:**
- **Drive Discovery**: Uses `CIM_DiskDrive` class to enumerate all physical drives within the chassis
- **Storage Extents**: Leverages `CIM_StorageExtent` for logical storage representation and capacity information
- **Device Associations**: Uses `CIM_SystemDevice` to associate drives with the system and chassis
- **Drive Health**: Provides SMART data and predictive failure information through CIM health properties

**Response Structure:**
```json
{
  "@odata.type": "#DriveCollection.DriveCollection",
  "@odata.id": "/redfish/v1/Chassis/{device-guid}/Drives",
  "Name": "Drive Collection",
  "Members@odata.count": 2,
  "Members": [
    {
      "@odata.id": "/redfish/v1/Chassis/{device-guid}/Drives/Drive1"
    },
    {
      "@odata.id": "/redfish/v1/Chassis/{device-guid}/Drives/Drive2"
    }
  ]
}
```

### GET /redfish/v1/Chassis/{device-guid}/EnvironmentMetrics - Environment Metrics Endpoint

- **Description**: Retrieves environmental metrics for the chassis including power and thermal data
- **Authentication**: Required
- **Parameters**:
  - `device-guid` (path): The unique identifier of the device/chassis
- **WS-Man Operations**:
  - `AMT_EnvironmentDetectionSettingData.Get()` - Environmental detection settings
  - `IPS_PowerManagementService.Get()` - Power consumption metrics
  - `AMT_EVENT_DATA.Pull()` - Environmental sensor event data

| Property Name | Category | CIM Object |
|:--------------|:---------|:-----------|
| TemperatureCelsius.Reading | Temperature | AMT_EVENT_DATA.EventData (Temperature) |
| TemperatureCelsius.DataSourceUri | Temperature | AMT_EVENT_DATA.EventSensorType Reference |
| HumiditPercent.Reading | Humidity | AMT_EnvironmentDetectionSettingData.HumidityDetection |
| PowerWatts.Reading | Power | IPS_PowerManagementService.PowerConsumedWatts |
| PowerWatts.MinValue | Power | IPS_PowerManagementService.MinPowerConsumption |
| PowerWatts.MaxValue | Power | IPS_PowerManagementService.MaxPowerConsumption |
| PowerWatts.AverageValue | Power | IPS_PowerManagementService.AveragePowerConsumption |
| EnergyJoules.Reading | Energy | IPS_PowerManagementService.AccumulatedEnergyConsumption |
| EnergykWh.Reading | Energy | IPS_PowerManagementService.AccumulatedEnergyConsumption |
| FanSpeedsPercent.Reading | Fan | CIM_Fan.DesiredSpeed |
| FanSpeedsPercent.DataSourceUri | Fan | CIM_Fan Instance Reference |
| Status.State | Status | CIM_ManagedSystemElement.EnabledState |
| Status.Health | Status | CIM_ManagedSystemElement.HealthState |

**Implementation Details:**
- **Environmental Detection**: Uses `AMT_EnvironmentDetectionSettingData` for environmental monitoring configuration and detection algorithms
- **Power Metrics**: Leverages `IPS_PowerManagementService` for real-time and historical power consumption data
- **Sensor Integration**: Integrates with `AMT_EVENT_DATA` for environmental sensor readings and event-based monitoring
- **Aggregated Metrics**: Provides chassis-level aggregation of environmental data from all contained components

**Response Structure:**
```json
{
  "@odata.type": "#EnvironmentMetrics.v1_3_0.EnvironmentMetrics",
  "@odata.id": "/redfish/v1/Chassis/{device-guid}/EnvironmentMetrics",
  "Id": "EnvironmentMetrics",
  "Name": "Chassis Environment Metrics",
  "TemperatureCelsius": {
    "Reading": 42.5,
    "DataSourceUri": "/redfish/v1/Chassis/{device-guid}/Thermal#/Temperatures/0"
  },
  "PowerWatts": {
    "Reading": 125.7,
    "MinValue": 45.2,
    "MaxValue": 185.3,
    "AverageValue": 78.9
  },
  "EnergyJoules": {
    "Reading": 1234567
  },
  "EnergykWh": {
    "Reading": 0.343
  },
  "FanSpeedsPercent": [
    {
      "Reading": 65.5,
      "DataSourceUri": "/redfish/v1/Chassis/{device-guid}/Thermal#/Fans/0"
    }
  ]
}
```

### GET /redfish/v1/Chassis/{device-guid}/FabricAdapters - Fabric Adapters Collection Endpoint

- **Description**: Retrieves a collection of fabric adapters within the chassis for high-speed interconnect management
- **Authentication**: Required
- **Parameters**:
  - `device-guid` (path): The unique identifier of the device/chassis
- **WS-Man Operations**:
  - `CIM_NetworkAdapter.Enumerate()` - Retrieves network adapter instances with fabric capabilities
  - `CIM_FibreChannelAdapter.Pull()` - Gets Fibre Channel adapter information
  - `CIM_InfiniBandController.Pull()` - InfiniBand controller data

| Property Name | Category | CIM Object |
|:--------------|:---------|:-----------|
| Members[@odata.id] | Collection | CIM_NetworkAdapter Instance References (Fabric) |
| Members@odata.count | Collection | CIM_NetworkAdapter.Enumerate() Result Count |
| FabricAdapter.Name | Adapter | CIM_NetworkAdapter.Name |
| FabricAdapter.Manufacturer | Adapter | CIM_NetworkAdapter.Manufacturer |
| FabricAdapter.Model | Adapter | CIM_NetworkAdapter.ProductName |
| FabricAdapter.SerialNumber | Adapter | CIM_NetworkAdapter.SerialNumber |
| FabricAdapter.PartNumber | Adapter | CIM_NetworkAdapter.PartNumber |
| FabricAdapter.SpeedGbps | Performance | CIM_NetworkAdapter.MaxSpeed |
| FabricAdapter.FirmwareVersion | Firmware | CIM_NetworkAdapter.DriverVersion |
| FabricAdapter.FabricType | Fabric | CIM_NetworkAdapter.NetworkConnectionMode |
| FabricAdapter.WWN | Fabric | CIM_FibreChannelAdapter.PermanentAddress |
| FabricAdapter.WWNN | Fabric | CIM_FibreChannelAdapter.NodeWWN |
| FabricAdapter.WWPN | Fabric | CIM_FibreChannelAdapter.PortWWN |
| FabricAdapter.InfiniBandGUID | Fabric | CIM_InfiniBandController.SystemName |
| Status.State | Status | CIM_ManagedSystemElement.EnabledState |
| Status.Health | Status | CIM_ManagedSystemElement.HealthState |

**Implementation Details:**
- **Fabric Types**: Supports multiple fabric types including InfiniBand, Fibre Channel, and Ethernet-based fabrics
- **High-Speed Interconnects**: Uses `CIM_NetworkAdapter` filtered by network connection mode to identify fabric-capable adapters
- **Fibre Channel**: Leverages `CIM_FibreChannelAdapter` for FC-specific properties like WWN, WWNN, and WWPN
- **InfiniBand Support**: Integrates `CIM_InfiniBandController` for InfiniBand-specific GUID and port information

**Response Structure:**
```json
{
  "@odata.type": "#FabricAdapterCollection.FabricAdapterCollection",
  "@odata.id": "/redfish/v1/Chassis/{device-guid}/FabricAdapters",
  "Name": "Fabric Adapter Collection",
  "Members@odata.count": 2,
  "Members": [
    {
      "@odata.id": "/redfish/v1/Chassis/{device-guid}/FabricAdapters/FabricAdapter1"
    },
    {
      "@odata.id": "/redfish/v1/Chassis/{device-guid}/FabricAdapters/FabricAdapter2"
    }
  ]
}
```

### GET /redfish/v1/Chassis/{device-guid}/LogServices - Log Services Collection Endpoint

- **Description**: Retrieves a collection of log services available for the chassis
- **Authentication**: Required
- **Parameters**:
  - `device-guid` (path): The unique identifier of the device/chassis
- **WS-Man Operations**:
  - `AMT_MessageLog.Enumerate()` - AMT system logs
  - `CIM_LogicalFile.Pull()` - Log file associations
  - `AMT_AuditLog.Get()` - Security audit logs

| Property Name | Category | CIM Object |
|:--------------|:---------|:-----------|
| Members[@odata.id] | Collection | AMT_MessageLog Instance References |
| Members@odata.count | Collection | AMT_MessageLog.Enumerate() Result Count |
| LogService.Name | LogService | AMT_MessageLog.Name |
| LogService.Description | LogService | AMT_MessageLog.Description |
| LogService.ServiceEnabled | LogService | AMT_MessageLog.EnabledState |
| LogService.MaxNumberOfRecords | LogService | AMT_MessageLog.MaxLogSize |
| LogService.OverWritePolicy | LogService | AMT_MessageLog.LogState |
| LogService.LogEntryType | LogService | AMT_MessageLog.LogFormat |
| LogService.LogPurgePolicy | LogService | AMT_MessageLog.LogBehavior |
| LogService.DateTimeLocalOffset | LogService | CIM_TimeService.TimeOffset |
| LogService.SyslogFacility | LogService | AMT_SystemLog.SyslogFacility |
| LogService.SyslogSeverity | LogService | AMT_SystemLog.SyslogSeverity |
| Status.State | Status | CIM_ManagedSystemElement.EnabledState |
| Status.Health | Status | CIM_ManagedSystemElement.HealthState |

**Implementation Details:**
- **AMT Message Logs**: Uses `AMT_MessageLog` class to access Intel AMT system and event logs
- **Audit Logging**: Leverages `AMT_AuditLog` for security-related audit trail and access logging
- **Log Management**: Provides log rotation, retention policies, and remote log forwarding capabilities
- **Event Integration**: Integrates with chassis-level events and environmental monitoring data

**Response Structure:**
```json
{
  "@odata.type": "#LogServiceCollection.LogServiceCollection",
  "@odata.id": "/redfish/v1/Chassis/{device-guid}/LogServices",
  "Name": "Log Service Collection",
  "Members@odata.count": 2,
  "Members": [
    {
      "@odata.id": "/redfish/v1/Chassis/{device-guid}/LogServices/SystemLog"
    },
    {
      "@odata.id": "/redfish/v1/Chassis/{device-guid}/LogServices/SecurityLog"
    }
  ]
}
```

### GET /redfish/v1/Chassis/{device-guid}/Memory - Memory Collection Endpoint

- **Description**: Retrieves a collection of memory modules within the chassis
- **Authentication**: Required
- **Parameters**:
  - `device-guid` (path): The unique identifier of the device/chassis
- **WS-Man Operations**:
  - `CIM_PhysicalMemory.Enumerate()` - Retrieves physical memory modules
  - `CIM_MemoryDevice.Pull()` - Gets memory device information
  - `CIM_SystemDevice.Pull()` - Memory associations with the system

| Property Name | Category | CIM Object |
|:--------------|:---------|:-----------|
| Members[@odata.id] | Collection | CIM_PhysicalMemory Instance References |
| Members@odata.count | Collection | CIM_PhysicalMemory.Enumerate() Result Count |
| Memory.Name | Memory | CIM_PhysicalMemory.Name |
| Memory.MemoryType | Memory | CIM_PhysicalMemory.MemoryType |
| Memory.MemoryDeviceType | Memory | CIM_PhysicalMemory.FormFactor |
| Memory.CapacityMiB | Memory | CIM_PhysicalMemory.Capacity |
| Memory.DataWidthBits | Memory | CIM_PhysicalMemory.DataWidth |
| Memory.BusWidthBits | Memory | CIM_PhysicalMemory.TotalWidth |
| Memory.SpeedMHz | Memory | CIM_PhysicalMemory.Speed |
| Memory.Manufacturer | Memory | CIM_PhysicalMemory.Manufacturer |
| Memory.SerialNumber | Memory | CIM_PhysicalMemory.SerialNumber |
| Memory.PartNumber | Memory | CIM_PhysicalMemory.PartNumber |
| Memory.DeviceLocator | Physical | CIM_PhysicalMemory.DeviceLocator |
| Memory.BankLocator | Physical | CIM_PhysicalMemory.BankLabel |
| Memory.RankCount | Memory | CIM_PhysicalMemory.Attributes |
| Memory.ErrorCorrection | Memory | CIM_PhysicalMemory.ErrorCorrection |
| Memory.VolatileRegionSizeLimitMiB | Memory | CIM_PhysicalMemory.MaxMemorySpeed |
| Status.State | Status | CIM_ManagedSystemElement.EnabledState |
| Status.Health | Status | CIM_ManagedSystemElement.HealthState |

**Implementation Details:**
- **Memory Enumeration**: Uses `CIM_PhysicalMemory` class to discover all memory modules installed in the chassis
- **Memory Types**: Supports various memory types including DDR3, DDR4, DDR5, and specialty memory modules
- **DIMM Details**: Provides comprehensive DIMM information including capacity, speed, manufacturer, and physical location
- **Error Correction**: Reports ECC capabilities and memory error correction status

**Response Structure:**
```json
{
  "@odata.type": "#MemoryCollection.MemoryCollection",
  "@odata.id": "/redfish/v1/Chassis/{device-guid}/Memory",
  "Name": "Memory Collection",
  "Members@odata.count": 4,
  "Members": [
    {
      "@odata.id": "/redfish/v1/Chassis/{device-guid}/Memory/DIMM1"
    },
    {
      "@odata.id": "/redfish/v1/Chassis/{device-guid}/Memory/DIMM2"
    },
    {
      "@odata.id": "/redfish/v1/Chassis/{device-guid}/Memory/DIMM3"
    },
    {
      "@odata.id": "/redfish/v1/Chassis/{device-guid}/Memory/DIMM4"
    }
  ]
}
```

### GET /redfish/v1/Chassis/{device-guid}/NetworkAdapters - Network Adapters Collection Endpoint

- **Description**: Retrieves a collection of network adapters within the chassis
- **Authentication**: Required
- **Parameters**:
  - `device-guid` (path): The unique identifier of the device/chassis
- **WS-Man Operations**:
  - `CIM_NetworkAdapter.Enumerate()` - Retrieves network adapter instances
  - `CIM_NetworkPort.Pull()` - Gets network port information
  - `CIM_EthernetAdapter.Get()` - Ethernet-specific adapter details

| Property Name | Category | CIM Object |
|:--------------|:---------|:-----------|
| Members[@odata.id] | Collection | CIM_NetworkAdapter Instance References |
| Members@odata.count | Collection | CIM_NetworkAdapter.Enumerate() Result Count |
| NetworkAdapter.Name | Adapter | CIM_NetworkAdapter.Name |
| NetworkAdapter.Manufacturer | Adapter | CIM_NetworkAdapter.Manufacturer |
| NetworkAdapter.Model | Adapter | CIM_NetworkAdapter.ProductName |
| NetworkAdapter.SerialNumber | Adapter | CIM_NetworkAdapter.SerialNumber |
| NetworkAdapter.PartNumber | Adapter | CIM_NetworkAdapter.PartNumber |
| NetworkAdapter.SpeedMbps | Performance | CIM_NetworkAdapter.MaxSpeed |
| NetworkAdapter.FirmwareVersion | Firmware | CIM_NetworkAdapter.DriverVersion |
| NetworkAdapter.NetworkPorts | Ports | CIM_NetworkPort Collection References |
| NetworkAdapter.NetworkDeviceFunctions | Functions | CIM_NetworkAdapter.DeviceFunctions |
| NetworkPorts.LinkStatus | Port | CIM_NetworkPort.LinkTechnology |
| NetworkPorts.SupportedLinkCapabilities | Port | CIM_NetworkPort.SupportedMaximumTransmissionUnit |
| NetworkPorts.AssociatedNetworkAddresses | Port | CIM_NetworkPort.PermanentAddress |
| NetworkPorts.PhysicalPortNumber | Physical | CIM_NetworkPort.PortNumber |
| Status.State | Status | CIM_ManagedSystemElement.EnabledState |
| Status.Health | Status | CIM_ManagedSystemElement.HealthState |

**Implementation Details:**
- **Network Discovery**: Uses `CIM_NetworkAdapter` to enumerate all network adapters including Ethernet, WiFi, and other network interfaces
- **Port Management**: Leverages `CIM_NetworkPort` for detailed port information including link status and capabilities
- **Ethernet Specific**: Integrates `CIM_EthernetAdapter` for Ethernet-specific properties and configuration
- **Multi-Function Support**: Supports network adapters with multiple functions and virtual interfaces

**Response Structure:**
```json
{
  "@odata.type": "#NetworkAdapterCollection.NetworkAdapterCollection",
  "@odata.id": "/redfish/v1/Chassis/{device-guid}/NetworkAdapters",
  "Name": "Network Adapter Collection",
  "Members@odata.count": 2,
  "Members": [
    {
      "@odata.id": "/redfish/v1/Chassis/{device-guid}/NetworkAdapters/NetworkAdapter1"
    },
    {
      "@odata.id": "/redfish/v1/Chassis/{device-guid}/NetworkAdapters/NetworkAdapter2"
    }
  ]
}
```

### GET /redfish/v1/Chassis/{device-guid}/PCIeDevices - PCIe Devices Collection Endpoint

- **Description**: Retrieves a collection of PCIe devices within the chassis
- **Authentication**: Required
- **Parameters**:
  - `device-guid` (path): The unique identifier of the device/chassis
- **WS-Man Operations**:
  - `CIM_PCIDevice.Enumerate()` - Retrieves PCIe device instances
  - `CIM_PCIController.Pull()` - Gets PCIe controller information
  - `CIM_SystemDevice.Pull()` - PCIe device associations

| Property Name | Category | CIM Object |
|:--------------|:---------|:-----------|
| Members[@odata.id] | Collection | CIM_PCIDevice Instance References |
| Members@odata.count | Collection | CIM_PCIDevice.Enumerate() Result Count |
| PCIeDevice.Name | Device | CIM_PCIDevice.Name |
| PCIeDevice.Manufacturer | Device | CIM_PCIDevice.Manufacturer |
| PCIeDevice.Model | Device | CIM_PCIDevice.ProductName |
| PCIeDevice.SerialNumber | Device | CIM_PCIDevice.SerialNumber |
| PCIeDevice.PartNumber | Device | CIM_PCIDevice.PartNumber |
| PCIeDevice.SKU | Device | CIM_PCIDevice.VendorEquipmentType |
| PCIeDevice.DeviceType | Device | CIM_PCIDevice.ClassCode |
| PCIeDevice.FirmwareVersion | Firmware | CIM_PCIDevice.DriverVersion |
| PCIeDevice.PCIeInterface.MaxPCIeType | Interface | CIM_PCIDevice.MaxDataWidth |
| PCIeDevice.PCIeInterface.MaxLanes | Interface | CIM_PCIDevice.MaxNumberOfPorts |
| PCIeDevice.PCIeInterface.PCIeType | Interface | CIM_PCIDevice.DataWidth |
| PCIeDevice.PCIeInterface.LanesInUse | Interface | CIM_PCIDevice.NumberOfPorts |
| PCIeDevice.PCIeFunctions | Functions | CIM_PCIDevice Collection References |
| PCIeDevice.SlotType | Physical | CIM_PCIController.AdapterType |
| PCIeDevice.SlotNumber | Physical | CIM_PCIController.DeviceNumber |
| Status.State | Status | CIM_ManagedSystemElement.EnabledState |
| Status.Health | Status | CIM_ManagedSystemElement.HealthState |

**Implementation Details:**
- **PCIe Discovery**: Uses `CIM_PCIDevice` to enumerate all PCIe devices including expansion cards, integrated controllers, and add-in cards
- **Controller Integration**: Leverages `CIM_PCIController` for PCIe controller-specific information and slot details
- **Multi-Function Devices**: Supports PCIe devices with multiple functions and virtual devices
- **Interface Details**: Provides comprehensive PCIe interface information including lane configuration and speed capabilities

**Response Structure:**
```json
{
  "@odata.type": "#PCIeDeviceCollection.PCIeDeviceCollection",
  "@odata.id": "/redfish/v1/Chassis/{device-guid}/PCIeDevices",
  "Name": "PCIe Device Collection",
  "Members@odata.count": 5,
  "Members": [
    {
      "@odata.id": "/redfish/v1/Chassis/{device-guid}/PCIeDevices/PCIeDevice1"
    },
    {
      "@odata.id": "/redfish/v1/Chassis/{device-guid}/PCIeDevices/PCIeDevice2"
    },
    {
      "@odata.id": "/redfish/v1/Chassis/{device-guid}/PCIeDevices/PCIeDevice3"
    },
    {
      "@odata.id": "/redfish/v1/Chassis/{device-guid}/PCIeDevices/PCIeDevice4"
    },
    {
      "@odata.id": "/redfish/v1/Chassis/{device-guid}/PCIeDevices/PCIeDevice5"
    }
  ]
}
```

### GET /redfish/v1/Chassis/{device-guid}/Sensors - Sensors Collection Endpoint

- **Description**: Retrieves a collection of sensors located in the chassis and sub-components
- **Authentication**: Required
- **Parameters**:
  - `device-guid` (path): The unique identifier of the device/chassis
- **WS-Man Operations**:
  - `AMT_EVENT_DATA.Enumerate()` - All sensor event data
  - `CIM_Sensor.Pull()` - Physical sensor information
  - `CIM_NumericSensor.Get()` - Numeric sensor readings

| Property Name | Category | CIM Object |
|:--------------|:---------|:-----------|
| Members[@odata.id] | Collection | AMT_EVENT_DATA Instance References |
| Members@odata.count | Collection | AMT_EVENT_DATA.Enumerate() Result Count |
| Sensor.Name | Sensor | AMT_EVENT_DATA.EventSensorType |
| Sensor.Reading | Sensor | AMT_EVENT_DATA.EventData |
| Sensor.ReadingType | Sensor | AMT_EVENT_DATA.EventData Type |
| Sensor.ReadingUnits | Sensor | CIM_NumericSensor.Units |
| Sensor.PhysicalContext | Physical | CIM_Sensor.DeviceID |
| Sensor.PhysicalSubContext | Physical | CIM_Sensor.ElementName |
| Sensor.ReadingRangeMin | Range | CIM_NumericSensor.MinValue |
| Sensor.ReadingRangeMax | Range | CIM_NumericSensor.MaxValue |
| Sensor.Accuracy | Accuracy | CIM_NumericSensor.Accuracy |
| Sensor.Precision | Accuracy | CIM_NumericSensor.Resolution |
| Sensor.SensingFrequency | Frequency | CIM_NumericSensor.SensingInterval |
| Status.State | Status | CIM_ManagedSystemElement.EnabledState |
| Status.Health | Status | CIM_ManagedSystemElement.HealthState |

**Implementation Details:**
- **Comprehensive Sensors**: Uses `AMT_EVENT_DATA` to enumerate all types of sensors including temperature, voltage, current, and fan sensors
- **Physical Sensors**: Leverages `CIM_Sensor` hierarchy for physical sensor information and capabilities
- **Numeric Readings**: Integrates `CIM_NumericSensor` for precise numeric sensor readings with units and ranges
- **Real-time Monitoring**: Provides real-time sensor data with configurable sensing intervals and event thresholds

**Response Structure:**
```json
{
  "@odata.type": "#SensorCollection.SensorCollection",
  "@odata.id": "/redfish/v1/Chassis/{device-guid}/Sensors",
  "Name": "Sensor Collection",
  "Members@odata.count": 12,
  "Members": [
    {
      "@odata.id": "/redfish/v1/Chassis/{device-guid}/Sensors/CPUTemp"
    },
    {
      "@odata.id": "/redfish/v1/Chassis/{device-guid}/Sensors/SystemFan1"
    },
    {
      "@odata.id": "/redfish/v1/Chassis/{device-guid}/Sensors/12VRail"
    }
  ]
}
```

### GET /redfish/v1/Chassis/{device-guid}/PowerSubsystem - Power Subsystem Endpoint

- **Description**: Retrieves detailed power subsystem information for the chassis (preferred over deprecated Power endpoint)
- **Authentication**: Required
- **Parameters**:
  - `device-guid` (path): The unique identifier of the device/chassis
- **WS-Man Operations**:
  - `IPS_PowerManagementService.Get()` - Intel power management capabilities
  - `CIM_PowerSupply.Enumerate()` - Power supply enumeration
  - `CIM_PowerManagementCapabilities.Get()` - Power management features

| Property Name | Category | CIM Object |
|:--------------|:---------|:-----------|
| PowerSupplies[@odata.id] | Collection | CIM_PowerSupply Instance References |
| PowerSupplies@odata.count | Collection | CIM_PowerSupply.Enumerate() Result Count |
| PowerSupplyRedundancy | Redundancy | CIM_RedundancySet.RedundancyStatus |
| AllocationPercent | Allocation | IPS_PowerManagementService.PowerAllocationPercent |
| CapacityWatts | Capacity | CIM_PowerSupply.TotalOutputPower |
| ConsumedWatts | Consumption | IPS_PowerManagementService.PowerConsumedWatts |
| PowerSupplies.EfficiencyPercent | Efficiency | CIM_PowerSupply.EfficiencyPercent |
| PowerSupplies.FirmwareVersion | Firmware | CIM_PowerSupply.FirmwareVersion |
| PowerSupplies.HotPluggable | Physical | CIM_PowerSupply.HotSwappable |
| PowerSupplies.InputVoltage | Input | CIM_PowerSupply.InputVoltage |
| PowerSupplies.LineInputVoltageType | Input | CIM_PowerSupply.InputVoltageRange |
| PowerSupplies.OutputVoltage | Output | CIM_PowerSupply.OutputVoltage |
| Status.State | Status | CIM_ManagedSystemElement.EnabledState |
| Status.Health | Status | CIM_ManagedSystemElement.HealthState |

**Implementation Details:**
- **Modern Power Management**: Replaces deprecated Power endpoint with comprehensive power subsystem information
- **Intel Power Services**: Leverages `IPS_PowerManagementService` for Intel-specific power management and monitoring
- **Power Supply Details**: Uses `CIM_PowerSupply` for detailed power supply information including efficiency and capabilities
- **Power Allocation**: Provides power budgeting and allocation management for chassis components

**Response Structure:**
```json
{
  "@odata.type": "#PowerSubsystem.v1_1_0.PowerSubsystem",
  "@odata.id": "/redfish/v1/Chassis/{device-guid}/PowerSubsystem",
  "Id": "PowerSubsystem",
  "Name": "Power Subsystem",
  "Status": {
    "State": "Enabled",
    "Health": "OK"
  },
  "CapacityWatts": 500,
  "AllocationPercent": 75.2,
  "PowerSupplies": {
    "@odata.id": "/redfish/v1/Chassis/{device-guid}/PowerSubsystem/PowerSupplies"
  },
  "PowerSupplyRedundancy": [
    {
      "RedundancyType": "NPlusOne",
      "MaxSupportedInGroup": 2,
      "MinNeededInGroup": 1,
      "Status": {
        "State": "Enabled",
        "Health": "OK"
      }
    }
  ]
}
```

### GET /redfish/v1/Chassis/{device-guid}/ThermalSubsystem - Thermal Subsystem Endpoint

- **Description**: Retrieves detailed thermal subsystem information for the chassis (preferred over deprecated Thermal endpoint)
- **Authentication**: Required
- **Parameters**:
  - `device-guid` (path): The unique identifier of the device/chassis
- **WS-Man Operations**:
  - `AMT_EnvironmentDetectionSettingData.Get()` - Environmental detection settings
  - `CIM_Fan.Enumerate()` - Fan enumeration and control
  - `CIM_TemperatureSensor.Pull()` - Temperature sensor data

| Property Name | Category | CIM Object |
|:--------------|:---------|:-----------|
| ThermalMetrics[@odata.id] | Metrics | AMT_EnvironmentDetectionSettingData Reference |
| Fans[@odata.id] | Collection | CIM_Fan Instance References |
| Fans@odata.count | Collection | CIM_Fan.Enumerate() Result Count |
| ThermalDirection | Thermal | CIM_Chassis.ThermalDirection |
| ThermalManagedByParent | Management | CIM_Chassis.ThermalManagedByParent |
| FanRedundancy | Redundancy | CIM_RedundancySet.RedundancyStatus |
| Fans.SpeedPercent | Fan | CIM_Fan.DesiredSpeed |
| Fans.SpeedRPM | Fan | CIM_Fan.ActiveCooling |
| Fans.Controllable | Fan | CIM_Fan.VariableSpeed |
| Fans.HotPluggable | Physical | CIM_Fan.HotSwappable |
| Fans.LocationIndicatorActive | Physical | CIM_Fan.StatusInfo |
| Fans.PhysicalContext | Physical | CIM_Fan.DeviceID |
| TemperatureSensors.ReadingCelsius | Temperature | CIM_TemperatureSensor.CurrentReading |
| TemperatureSensors.PhysicalContext | Physical | CIM_TemperatureSensor.DeviceID |
| Status.State | Status | CIM_ManagedSystemElement.EnabledState |
| Status.Health | Status | CIM_ManagedSystemElement.HealthState |

**Implementation Details:**
- **Modern Thermal Management**: Replaces deprecated Thermal endpoint with comprehensive thermal subsystem information
- **Environmental Integration**: Uses `AMT_EnvironmentDetectionSettingData` for environmental monitoring and thermal policies
- **Fan Management**: Leverages `CIM_Fan` for detailed fan control, monitoring, and redundancy management
- **Temperature Monitoring**: Integrates `CIM_TemperatureSensor` for comprehensive temperature monitoring across chassis components

**Response Structure:**
```json
{
  "@odata.type": "#ThermalSubsystem.v1_3_0.ThermalSubsystem",
  "@odata.id": "/redfish/v1/Chassis/{device-guid}/ThermalSubsystem",
  "Id": "ThermalSubsystem",
  "Name": "Thermal Subsystem",
  "Status": {
    "State": "Enabled",
    "Health": "OK"
  },
  "ThermalMetrics": {
    "@odata.id": "/redfish/v1/Chassis/{device-guid}/ThermalSubsystem/ThermalMetrics"
  },
  "Fans": {
    "@odata.id": "/redfish/v1/Chassis/{device-guid}/ThermalSubsystem/Fans"
  },
  "FanRedundancy": [
    {
      "RedundancyType": "NPlusOne",
      "MaxSupportedInGroup": 3,
      "MinNeededInGroup": 2,
      "Status": {
        "State": "Enabled",
        "Health": "OK"
      }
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

| Property Name | Category | CIM Object |
|:--------------|:---------|:-----------|
| ResetType | Action | CIM_PowerManagementService.PowerState |
| PowerCycle | Action | CIM_PowerManagementService.RequestPowerStateChange(PowerState=5) |
| ForceRestart | Action | CIM_PowerManagementService.RequestPowerStateChange(PowerState=11) |
| MessageId | Response | Action Result Status |
| Message | Response | Action Result Description |
| MessageArgs | Response | Action Parameters |
| Severity | Response | Result Severity Level |

**Implementation Details:**
- **Power State Management**: Integrates both standard `CIM_PowerManagementService` and Intel-specific `IPS_PowerManagementService` for comprehensive power control
- **Reset Operations**: Supports PowerCycle (Power State 5) and ForceRestart operations through WS-Man power state change requests
- **Security Integration**: Leverages `AMT_BootCapabilities` for physical security features like power button locks and reset button security
- **Async Operations**: Power operations may be executed asynchronously with task monitoring capabilities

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