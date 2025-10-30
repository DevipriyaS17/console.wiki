# Redfish Systems Resource

## Table of Contents

- [Category - Device-Specific](#category---device-specific)
- [Overview](#overview)
  - [Computer System Management](#computer-system-management)
  - [Processor Resources and Monitoring](#processor-resources-and-monitoring)
  - [Memory Resources and Configuration](#memory-resources-and-configuration)
  - [Storage Device Management](#storage-device-management)
  - [Network Interface Control](#network-interface-control)
  - [Boot Configuration and Management](#boot-configuration-and-management)
  - [Power State and Control](#power-state-and-control)
  - [System Security and Credentials](#system-security-and-credentials)
  - [Firmware and BIOS Management](#firmware-and-bios-management)
  - [Graphics and Video Controllers](#graphics-and-video-controllers)
  - [PCIe Device Enumeration](#pcie-device-enumeration)
  - [System-Level Actions](#system-level-actions)
- [URIs - Supported](#uris---supported)
- [URIs - Not Supported](#uris---not-supported)
- [URIs - To be Analysed](#uris---to-be-analysed)
  - [GET /redfish/v1/Systems - Systems Collection Endpoint](#get-redfishv1systems---systems-collection-endpoint)
  - [GET /redfish/v1/Systems/{device-guid} - Individual System Endpoint](#get-redfishv1systemsdevice-guid---individual-system-endpoint)
  - [GET /redfish/v1/Systems/{device-guid}/Processors - Processors Collection Endpoint](#get-redfishv1systemsdevice-guidprocessors---processors-collection-endpoint)
  - [GET /redfish/v1/Systems/{device-guid}/Memory - Memory Collection Endpoint](#get-redfishv1systemsdevice-guidmemory---memory-collection-endpoint)
  - [GET /redfish/v1/Systems/{device-guid}/MemoryDomains - Memory Domains Collection Endpoint](#get-redfishv1systemsdevice-guidmemorydomains---memory-domains-collection-endpoint)
  - [GET /redfish/v1/Systems/{device-guid}/Storage - Storage Collection Endpoint](#get-redfishv1systemsdevice-guidstorage---storage-collection-endpoint)
  - [GET /redfish/v1/Systems/{device-guid}/SimpleStorage - Simple Storage Collection Endpoint](#get-redfishv1systemsdevice-guidsimplestorage---simple-storage-collection-endpoint)
  - [GET /redfish/v1/Systems/{device-guid}/EthernetInterfaces - Ethernet Interfaces Collection Endpoint](#get-redfishv1systemsdevice-guidethernetinterfaces---ethernet-interfaces-collection-endpoint)
  - [GET /redfish/v1/Systems/{device-guid}/NetworkInterfaces - Network Interfaces Collection Endpoint](#get-redfishv1systemsdevice-guidnetworkinterfaces---network-interfaces-collection-endpoint)
  - [GET /redfish/v1/Systems/{device-guid}/Bios - BIOS Configuration Endpoint](#get-redfishv1systemsdevice-guidbios---bios-configuration-endpoint)
  - [GET /redfish/v1/Systems/{device-guid}/SecureBoot - Secure Boot Configuration Endpoint](#get-redfishv1systemsdevice-guidsecureboot---secure-boot-configuration-endpoint)
  - [GET /redfish/v1/Systems/{device-guid}/BootOptions - Boot Options Collection Endpoint](#get-redfishv1systemsdevice-guidbootoptions---boot-options-collection-endpoint)
  - [GET /redfish/v1/Systems/{device-guid}/LogServices - Log Services Collection Endpoint](#get-redfishv1systemsdevice-guidlogservices---log-services-collection-endpoint)
  - [GET /redfish/v1/Systems/{device-guid}/PCIeDevices - PCIe Devices Collection Endpoint](#get-redfishv1systemsdevice-guidpciedevices---pcie-devices-collection-endpoint)
  - [GET /redfish/v1/Systems/{device-guid}/PCIeFunctions - PCIe Functions Collection Endpoint](#get-redfishv1systemsdevice-guidpciefunctions---pcie-functions-collection-endpoint)
  - [GET /redfish/v1/Systems/{device-guid}/GraphicsControllers - Graphics Controllers Collection Endpoint](#get-redfishv1systemsdevice-guidgraphicscontrollers---graphics-controllers-collection-endpoint)
  - [GET /redfish/v1/Systems/{device-guid}/FabricAdapters - Fabric Adapters Collection Endpoint](#get-redfishv1systemsdevice-guidfabricadapters---fabric-adapters-collection-endpoint)
  - [GET /redfish/v1/Systems/{device-guid}/Certificates - Certificates Collection Endpoint](#get-redfishv1systemsdevice-guidcertificates---certificates-collection-endpoint)
  - [GET /redfish/v1/Systems/{device-guid}/OperatingSystem - Operating System Information Endpoint](#get-redfishv1systemsdevice-guidoperatingsystem---operating-system-information-endpoint)
  - [POST /redfish/v1/Systems/{device-guid}/Actions/ComputerSystem.Reset - System Actions](#post-redfishv1systemsdevice-guidactionscomputersystemreset---system-actions)
  - [Error Responses](#error-responses)

## Category - Device-Specific

## Overview

The Systems resource represents computer or system instances in the Redfish data model, providing comprehensive information about the software-visible resources and computing capabilities of managed devices. This resource is device-specific and handles the aggregation of processor, memory, storage, and network data from Intel Active Management Technology (AMT) enabled devices.

### Computer System Management

- Computer system identification and basic information
- System manufacturer, model, and serial number data
- System asset tracking and inventory management
- System health and status monitoring
- Power state management and control
- Boot configuration and override settings
- System-level security and attestation via Certificates collection

### Processor Resources and Monitoring

- Processor enumeration and detailed specifications
- CPU core count, thread count, and architecture information
- Processor clock speeds and performance capabilities
- Processor cache configuration and hierarchy
- Processor health monitoring and status reporting
- Processor metrics and utilization data

### Memory Resources and Configuration

- Physical memory module enumeration and details
- Memory capacity, speed, and technology specifications
- Memory domain configuration and topology mapping via MemoryDomains endpoint
- Memory health monitoring and error detection
- Memory allocation and usage statistics
- DIMM-level information and status reporting

### Storage Device Management

- Storage device enumeration and capabilities via Storage collection
- Storage controller management and configuration
- Drive health monitoring and predictive failure analysis
- Storage capacity and utilization reporting
- Simple storage interface management via SimpleStorage endpoint
- Storage security and encryption capabilities

### Network Interface Control

- Ethernet interface management and configuration via EthernetInterfaces collection
- Network adapter enumeration and capabilities
- IP address configuration and network settings
- VLAN configuration and management
- Network interface health and performance monitoring
- Advanced network interface management via NetworkInterfaces endpoint

### Boot Configuration and Management

- Boot device selection and ordering configuration
- UEFI boot options management via BootOptions collection
- Secure boot configuration and key management via SecureBoot endpoint
- Boot mode selection (Legacy/UEFI) and compatibility settings
- One-time boot override capabilities and temporary boot device selection
- Boot progress monitoring and diagnostics

### Power State and Control

- System power state monitoring and management
- Power consumption metrics and efficiency reporting
- Power restoration policy configuration
- Graceful shutdown and restart capabilities
- Power mode optimization and energy management
- Wake-on-LAN and remote power control

### System Security and Credentials

- System security configuration and management
- Certificate-based device identity and attestation via Certificates collection
- Secure boot configuration and trusted platform module (TPM) integration
- Key management and cryptographic capabilities
- Hardware security features and trust verification
- System integrity measurement and attestation

### Firmware and BIOS Management

- BIOS configuration access and management via Bios endpoint
- Firmware version reporting and update capabilities
- BIOS setting modification and validation
- Firmware security and integrity verification
- Boot firmware configuration and optimization
- System firmware diagnostics and troubleshooting

### Graphics and Video Controllers

- Graphics controller enumeration and capabilities via GraphicsControllers collection
- Video output configuration and management
- Graphics performance monitoring and optimization
- Display adapter information and driver details
- Multi-monitor configuration and management
- Graphics memory allocation and usage reporting

### PCIe Device Enumeration

- PCIe device discovery and enumeration via PCIeDevices collection
- PCIe function management and configuration via PCIeFunctions collection
- PCIe slot information and device mapping
- PCIe device health monitoring and status reporting
- PCIe configuration space access and management
- PCIe device power management and optimization

### System-Level Actions

- System reset and power control actions
- Graceful shutdown and restart operations
- System configuration export and import capabilities
- Decommissioning and system cleanup operations
- Resource block management for composable systems
- System maintenance and diagnostic operations

## URIs - Supported

This section lists the Redfish Systems URIs that are currently supported by the Intel AMT implementation.

## URIs - Not Supported

This section lists the Redfish Systems URIs that are not currently supported but may be considered for future implementation.

## URIs - To be Analysed

### GET /redfish/v1/Systems - Systems Collection Endpoint

- **Description**: Retrieves the collection of computer systems managed by this service
- **Parameters**: None
- **WS-Man Operations**:
  - `CIM_ComputerSystem.Enumerate()` - Enumerates all computer systems
  - `AMT_GeneralSystemDefenseEvent.Enumerate()` - System defense and security events
  - `IPS_HostBasedSetupService.Pull()` - Host-based setup service data


| Name Property | Category | CIM Object |
|:--------------|:---------|:-----------|
| Members.@odata.id | Collection | CIM_ComputerSystem.Name |
| Members@odata.count | Collection | CIM_ComputerSystem.Enumerate().Count |
| Name | Collection | Static: "Computer System Collection" |
| Description | Collection | Static: "Collection of Computer Systems" |

**Example Response Structure:**
```json
{
  "@odata.type": "#ComputerSystemCollection.ComputerSystemCollection",
  "@odata.id": "/redfish/v1/Systems",
  "Name": "Computer System Collection",
  "Description": "Collection of Computer Systems",
  "Members@odata.count": 1,
  "Members": [
    {
      "@odata.id": "/redfish/v1/Systems/{device-guid}"
    }
  ]
}
```

### GET /redfish/v1/Systems/{device-guid} - Individual System Endpoint

- **Description**: Retrieves detailed information about a specific computer system
- **Parameters**:
  - `device-guid` (path): The unique identifier of the device/system
- **WS-Man Operations**:
  - `CIM_ComputerSystem.Get()` - Retrieves system information
  - `CIM_BIOSElement.Get()` - BIOS/firmware information
  - `CIM_PhysicalComputerSystemView.Get()` - Physical system view
  - `AMT_GeneralSettings.Get()` - General system settings


| Name Property | Category | CIM Object |
|:--------------|:---------|:-----------|
| SystemType | System | CIM_ComputerSystem.ElementName |
| Manufacturer | Asset | CIM_ComputerSystem.Manufacturer |
| Model | Asset | CIM_ComputerSystem.Model |
| SerialNumber | Asset | CIM_ComputerSystem.SerialNumber |
| PartNumber | Asset | CIM_ComputerSystem.PartNumber |
| AssetTag | Asset | CIM_ComputerSystem.AssetTag |
| SKU | Asset | CIM_ComputerSystem.IdentifyingNumber |
| UUID | System | CIM_ComputerSystem.UUID |
| HostName | Network | CIM_ComputerSystem.DNSHostName |
| PowerState | Power | CIM_AssociatedPowerManagementService.PowerState |
| BiosVersion | Firmware | CIM_BIOSElement.Version |
| ProcessorSummary.Count | Processor | CIM_Processor.Enumerate().Count |
| ProcessorSummary.Model | Processor | CIM_Processor.Family |
| MemorySummary.TotalSystemMemoryGiB | Memory | CIM_PhysicalMemory.Capacity |
| Status.State | Status | CIM_ManagedSystemElement.EnabledState |
| Status.Health | Status | CIM_ManagedSystemElement.HealthState |
| IndicatorLED | Physical | CIM_PhysicalComputerSystemView.LedState |
| LocationIndicatorActive | Physical | CIM_PhysicalComputerSystemView.LedState |
| Boot.BootSourceOverrideEnabled | Boot | AMT_BootSettingData.OwningEntity |
| Boot.BootSourceOverrideTarget | Boot | AMT_BootSettingData.StructuredBootString |

**Example Response Structure:**
```json
{
  "@odata.type": "#ComputerSystem.v1_26_0.ComputerSystem",
  "@odata.id": "/redfish/v1/Systems/{device-guid}",
  "Id": "{device-guid}",
  "Name": "Computer System",
  "SystemType": "Physical",
  "Manufacturer": "Intel Corporation",
  "Model": "AMT Enabled System",
  "SerialNumber": "SYS123456789",
  "PartNumber": "SYSPART-12345",
  "AssetTag": "ASSET-TAG-001",
  "SKU": "AMT-SKU-001",
  "UUID": "12345678-1234-1234-1234-123456789abc",
  "HostName": "amt-system-001",
  "PowerState": "On",
  "BiosVersion": "AMT BIOS v2.1.0",
  "ProcessorSummary": {
    "Count": 1,
    "Model": "Intel(R) Core(TM) i7-8700K CPU @ 3.70GHz",
    "Status": {
      "State": "Enabled",
      "Health": "OK"
    }
  },
  "MemorySummary": {
    "TotalSystemMemoryGiB": 16,
    "Status": {
      "State": "Enabled",
      "Health": "OK"
    }
  },
  "Status": {
    "State": "Enabled",
    "Health": "OK"
  },
  "IndicatorLED": "Off",
  "LocationIndicatorActive": false,
  "Boot": {
    "BootSourceOverrideEnabled": "Disabled",
    "BootSourceOverrideTarget": "None",
    "BootSourceOverrideMode": "UEFI",
    "BootOrder": ["Boot0001", "Boot0002", "Boot0003"],
    "BootOptions": {
      "@odata.id": "/redfish/v1/Systems/{device-guid}/BootOptions"
    }
  },
  "Processors": {
    "@odata.id": "/redfish/v1/Systems/{device-guid}/Processors"
  },
  "Memory": {
    "@odata.id": "/redfish/v1/Systems/{device-guid}/Memory"
  },
  "Storage": {
    "@odata.id": "/redfish/v1/Systems/{device-guid}/Storage"
  },
  "EthernetInterfaces": {
    "@odata.id": "/redfish/v1/Systems/{device-guid}/EthernetInterfaces"
  },
  "Bios": {
    "@odata.id": "/redfish/v1/Systems/{device-guid}/Bios"
  },
  "SecureBoot": {
    "@odata.id": "/redfish/v1/Systems/{device-guid}/SecureBoot"
  },
  "Links": {
    "Chassis": [
      {
        "@odata.id": "/redfish/v1/Chassis/{device-guid}"
      }
    ],
    "ManagedBy": [
      {
        "@odata.id": "/redfish/v1/Managers/{device-guid}"
      }
    ]
  },
  "Actions": {
    "#ComputerSystem.Reset": {
      "target": "/redfish/v1/Systems/{device-guid}/Actions/ComputerSystem.Reset",
      "ResetType@Redfish.AllowableValues": [
        "On",
        "ForceOff",
        "GracefulShutdown",
        "GracefulRestart",
        "ForceRestart",
        "PowerCycle"
      ]
    }
  }
}
```

### GET /redfish/v1/Systems/{device-guid}/Processors - Processors Collection Endpoint

- **Description**: Retrieves the collection of processors in the system
- **WS-Man Operations**:
  - `CIM_Processor.Enumerate()` - Processor enumeration
  - `CIM_ProcessorCapabilities.Pull()` - Processor capabilities
  - `CIM_PhysicalProcessor.Pull()` - Physical processor information

| Property Name | Category | CIM Object |
|:--------------|:---------|:-----------|
| Members.@odata.id | Collection | CIM_Processor.DeviceID |
| Members@odata.count | Collection | CIM_Processor.Enumerate().Count |
| Name | Collection | Static: "Processors Collection" |
| Description | Collection | Static: "Collection of Processors for this System" |

**Example Response Structure:**
```json
{
  "@odata.type": "#ProcessorCollection.ProcessorCollection",
  "@odata.id": "/redfish/v1/Systems/{device-guid}/Processors",
  "Name": "Processors Collection",
  "Description": "Collection of Processors for this System",
  "Members@odata.count": 1,
  "Members": [
    {
      "@odata.id": "/redfish/v1/Systems/{device-guid}/Processors/CPU0"
    }
  ]
}
```

### GET /redfish/v1/Systems/{device-guid}/Memory - Memory Collection Endpoint

- **Description**: Retrieves the collection of memory modules in the system
- **WS-Man Operations**:
  - `CIM_PhysicalMemory.Enumerate()` - Memory module enumeration
  - `CIM_MemoryCapacity.Pull()` - Memory capacity information
  - `CIM_SystemMemory.Pull()` - System memory configuration

| Property Name | Category | CIM Object |
|:--------------|:---------|:-----------|
| Members.@odata.id | Collection | CIM_PhysicalMemory.Tag |
| Members@odata.count | Collection | CIM_PhysicalMemory.Enumerate().Count |
| Name | Collection | Static: "Memory Collection" |
| Description | Collection | Static: "Collection of Memory for this System" |

**Example Response Structure:**
```json
{
  "@odata.type": "#MemoryCollection.MemoryCollection",
  "@odata.id": "/redfish/v1/Systems/{device-guid}/Memory",
  "Name": "Memory Collection",
  "Description": "Collection of Memory for this System",
  "Members@odata.count": 2,
  "Members": [
    {
      "@odata.id": "/redfish/v1/Systems/{device-guid}/Memory/DIMM0"
    },
    {
      "@odata.id": "/redfish/v1/Systems/{device-guid}/Memory/DIMM1"
    }
  ]
}
```

### GET /redfish/v1/Systems/{device-guid}/MemoryDomains - Memory Domains Collection Endpoint

- **Description**: Retrieves the collection of memory domains for the system
- **WS-Man Operations**:
  - `CIM_MemoryPool.Enumerate()` - Memory pool enumeration
  - `CIM_SystemMemoryResources.Pull()` - System memory resources
  - `CIM_MemoryMappedIO.Pull()` - Memory-mapped I/O configuration

| Property Name | Category | CIM Object |
|:--------------|:---------|:-----------|
| Members.@odata.id | Collection | CIM_MemoryPool.PoolID |
| Members@odata.count | Collection | CIM_MemoryPool.Enumerate().Count |
| Name | Collection | Static: "Memory Domains Collection" |
| Description | Collection | Static: "Collection of Memory Domains for this System" |

**Example Response Structure:**
```json
{
  "@odata.type": "#MemoryDomainCollection.MemoryDomainCollection",
  "@odata.id": "/redfish/v1/Systems/{device-guid}/MemoryDomains",
  "Name": "Memory Domains Collection",
  "Description": "Collection of Memory Domains for this System",
  "Members@odata.count": 1,
  "Members": [
    {
      "@odata.id": "/redfish/v1/Systems/{device-guid}/MemoryDomains/MemoryDomain0"
    }
  ]
}
```

### GET /redfish/v1/Systems/{device-guid}/Storage - Storage Collection Endpoint

- **Description**: Retrieves the collection of storage subsystems in the system
- **WS-Man Operations**:
  - `CIM_StorageExtent.Enumerate()` - Storage extent enumeration
  - `CIM_DiskDrive.Enumerate()` - Disk drive enumeration
  - `CIM_StorageController.Pull()` - Storage controller information

| Property Name | Category | CIM Object |
|:--------------|:---------|:-----------|
| Members.@odata.id | Collection | CIM_StorageExtent.ElementName |
| Members@odata.count | Collection | CIM_StorageExtent.Enumerate().Count |
| Name | Collection | Static: "Storage Collection" |
| Description | Collection | Static: "Collection of Storage for this System" |

**Example Response Structure:**
```json
{
  "@odata.type": "#StorageCollection.StorageCollection",
  "@odata.id": "/redfish/v1/Systems/{device-guid}/Storage",
  "Name": "Storage Collection",
  "Description": "Collection of Storage for this System",
  "Members@odata.count": 1,
  "Members": [
    {
      "@odata.id": "/redfish/v1/Systems/{device-guid}/Storage/Storage0"
    }
  ]
}
```

### GET /redfish/v1/Systems/{device-guid}/SimpleStorage - Simple Storage Collection Endpoint

- **Description**: Retrieves the collection of simple storage controllers in the system
- **WS-Man Operations**:
  - `CIM_StorageController.Enumerate()` - Storage controller enumeration
  - `CIM_ControllerConfigurationService.Pull()` - Controller configuration
  - `CIM_MassStorageService.Pull()` - Mass storage service information

| Property Name | Category | CIM Object |
|:--------------|:---------|:-----------|
| Members.@odata.id | Collection | CIM_StorageController.ElementName |
| Members@odata.count | Collection | CIM_StorageController.Enumerate().Count |
| Name | Collection | Static: "Simple Storage Collection" |
| Description | Collection | Static: "Collection of Simple Storage for this System" |

**Example Response Structure:**
```json
{
  "@odata.type": "#SimpleStorageCollection.SimpleStorageCollection",
  "@odata.id": "/redfish/v1/Systems/{device-guid}/SimpleStorage",
  "Name": "Simple Storage Collection",
  "Description": "Collection of Simple Storage for this System",
  "Members@odata.count": 1,
  "Members": [
    {
      "@odata.id": "/redfish/v1/Systems/{device-guid}/SimpleStorage/SimpleStorage0"
    }
  ]
}
```

### GET /redfish/v1/Systems/{device-guid}/EthernetInterfaces - Ethernet Interfaces Collection Endpoint

- **Description**: Retrieves the collection of Ethernet interfaces for the system
- **WS-Man Operations**:
  - `CIM_EthernetPort.Enumerate()` - Ethernet port enumeration
  - `CIM_NetworkAdapter.Pull()` - Network adapter information
  - `AMT_EthernetPortSettings.Pull()` - AMT-specific Ethernet settings

| Property Name | Category | CIM Object |
|:--------------|:---------|:-----------|
| Members.@odata.id | Collection | CIM_EthernetPort.DeviceID |
| Members@odata.count | Collection | CIM_EthernetPort.Enumerate().Count |
| Name | Collection | Static: "Ethernet Interfaces Collection" |
| Description | Collection | Static: "Collection of Ethernet Interfaces for this System" |

**Example Response Structure:**
```json
{
  "@odata.type": "#EthernetInterfaceCollection.EthernetInterfaceCollection",
  "@odata.id": "/redfish/v1/Systems/{device-guid}/EthernetInterfaces",
  "Name": "Ethernet Interfaces Collection",
  "Description": "Collection of Ethernet Interfaces for this System",
  "Members@odata.count": 1,
  "Members": [
    {
      "@odata.id": "/redfish/v1/Systems/{device-guid}/EthernetInterfaces/eth0"
    }
  ]
}
```

### GET /redfish/v1/Systems/{device-guid}/NetworkInterfaces - Network Interfaces Collection Endpoint

- **Description**: Retrieves the collection of network interfaces for the system
- **WS-Man Operations**:
  - `CIM_NetworkAdapter.Enumerate()` - Network adapter enumeration
  - `CIM_WiFiEndpoint.Pull()` - WiFi endpoint information
  - `CIM_NetworkPortConfigurationService.Pull()` - Network port configuration

| Property Name | Category | CIM Object |
|:--------------|:---------|:-----------|
| Members.@odata.id | Collection | CIM_NetworkAdapter.DeviceID |
| Members@odata.count | Collection | CIM_NetworkAdapter.Enumerate().Count |
| Name | Collection | Static: "Network Interfaces Collection" |
| Description | Collection | Static: "Collection of Network Interfaces for this System" |

**Example Response Structure:**
```json
{
  "@odata.type": "#NetworkInterfaceCollection.NetworkInterfaceCollection",
  "@odata.id": "/redfish/v1/Systems/{device-guid}/NetworkInterfaces",
  "Name": "Network Interfaces Collection",
  "Description": "Collection of Network Interfaces for this System",
  "Members@odata.count": 1,
  "Members": [
    {
      "@odata.id": "/redfish/v1/Systems/{device-guid}/NetworkInterfaces/NetworkInterface0"
    }
  ]
}
```

### GET /redfish/v1/Systems/{device-guid}/Bios - BIOS Configuration Endpoint

- **Description**: Retrieves BIOS configuration and settings for the system
- **WS-Man Operations**:
  - `CIM_BIOSElement.Get()` - BIOS element information
  - `AMT_BIOSPassword.Get()` - BIOS password configuration
  - `CIM_BIOSService.Pull()` - BIOS service capabilities

| Property Name | Category | CIM Object |
|:--------------|:---------|:-----------|
| Id | BIOS | Static: "BIOS" |
| Name | BIOS | Static: "BIOS Configuration Current Settings" |
| Description | BIOS | Static: "BIOS Configuration Current Settings" |
| AttributeRegistry | BIOS | Static: "BiosAttributeRegistry.v1_0_0" |
| Attributes | BIOS | CIM_BIOSElement.Characteristics |

**Example Response Structure:**
```json
{
  "@odata.type": "#Bios.v1_1_0.Bios",
  "@odata.id": "/redfish/v1/Systems/{device-guid}/Bios",
  "Id": "BIOS",
  "Name": "BIOS Configuration Current Settings",
  "Description": "BIOS Configuration Current Settings",
  "AttributeRegistry": "BiosAttributeRegistry.v1_0_0",
  "Attributes": {
    "BootMode": "Uefi",
    "ProcVirtualization": "Enabled",
    "ProcHyperthreading": "Enabled",
    "BootOrderPolicy": "EfiFirst"
  },
  "Actions": {
    "#Bios.ResetBios": {
      "target": "/redfish/v1/Systems/{device-guid}/Bios/Actions/Bios.ResetBios"
    },
    "#Bios.ChangePassword": {
      "target": "/redfish/v1/Systems/{device-guid}/Bios/Actions/Bios.ChangePassword"
    }
  }
}
```

### GET /redfish/v1/Systems/{device-guid}/SecureBoot - Secure Boot Configuration Endpoint

- **Description**: Retrieves secure boot configuration and status for the system
- **WS-Man Operations**:
  - `CIM_CertificateAuthority.Pull()` - Certificate authority information
  - `AMT_PublicKeyManagementService.Get()` - Public key management
  - `CIM_UEFISecureBoot.Get()` - UEFI secure boot status

| Property Name | Category | CIM Object |
|:--------------|:---------|:-----------|
| SecureBootEnable | SecureBoot | CIM_UEFISecureBoot.SecureBootEnable |
| SecureBootCurrentBoot | SecureBoot | CIM_UEFISecureBoot.SecureBootCurrentBoot |
| SecureBootMode | SecureBoot | CIM_UEFISecureBoot.SecureBootMode |
| SecureBootDatabases | SecureBoot | CIM_CertificateAuthority.TrustedCertificates |

**Example Response Structure:**
```json
{
  "@odata.type": "#SecureBoot.v1_1_0.SecureBoot",
  "@odata.id": "/redfish/v1/Systems/{device-guid}/SecureBoot",
  "Id": "SecureBoot",
  "Name": "UEFI SecureBoot",
  "Description": "UEFI SecureBoot Configuration",
  "SecureBootEnable": true,
  "SecureBootCurrentBoot": "Enabled",
  "SecureBootMode": "UserMode",
  "SecureBootDatabases": {
    "@odata.id": "/redfish/v1/Systems/{device-guid}/SecureBoot/SecureBootDatabases"
  },
  "Actions": {
    "#SecureBoot.ResetKeys": {
      "target": "/redfish/v1/Systems/{device-guid}/SecureBoot/Actions/SecureBoot.ResetKeys",
      "ResetKeysType@Redfish.AllowableValues": [
        "ResetAllKeysToDefault",
        "DeleteAllKeys"
      ]
    }
  }
}
```

### GET /redfish/v1/Systems/{device-guid}/BootOptions - Boot Options Collection Endpoint

- **Description**: Retrieves the collection of boot options for the system
- **WS-Man Operations**:
  - `AMT_BootSettingData.Enumerate()` - Boot setting enumeration
  - `CIM_BootConfigSetting.Pull()` - Boot configuration settings
  - `CIM_BootService.Pull()` - Boot service information

| Property Name | Category | CIM Object |
|:--------------|:---------|:-----------|
| Members.@odata.id | Collection | AMT_BootSettingData.InstanceID |
| Members@odata.count | Collection | AMT_BootSettingData.Enumerate().Count |
| Name | Collection | Static: "Boot Options Collection" |
| Description | Collection | Static: "Collection of Boot Options for this System" |

**Example Response Structure:**
```json
{
  "@odata.type": "#BootOptionCollection.BootOptionCollection",
  "@odata.id": "/redfish/v1/Systems/{device-guid}/BootOptions",
  "Name": "Boot Options Collection",
  "Description": "Collection of Boot Options for this System",
  "Members@odata.count": 3,
  "Members": [
    {
      "@odata.id": "/redfish/v1/Systems/{device-guid}/BootOptions/Boot0001"
    },
    {
      "@odata.id": "/redfish/v1/Systems/{device-guid}/BootOptions/Boot0002"
    },
    {
      "@odata.id": "/redfish/v1/Systems/{device-guid}/BootOptions/Boot0003"
    }
  ]
}
```

### GET /redfish/v1/Systems/{device-guid}/LogServices - Log Services Collection Endpoint

- **Description**: Retrieves the collection of log services for the system
- **WS-Man Operations**:
  - `AMT_MessageLog.Enumerate()` - Message log enumeration
  - `CIM_LogEntry.Pull()` - Log entry information
  - `AMT_AuditLog.Pull()` - Audit log information

| Property Name | Category | CIM Object |
|:--------------|:---------|:-----------|
| Members.@odata.id | Collection | AMT_MessageLog.InstanceID |
| Members@odata.count | Collection | AMT_MessageLog.Enumerate().Count |
| Name | Collection | Static: "Log Services Collection" |
| Description | Collection | Static: "Collection of Log Services for this System" |

**Example Response Structure:**
```json
{
  "@odata.type": "#LogServiceCollection.LogServiceCollection",
  "@odata.id": "/redfish/v1/Systems/{device-guid}/LogServices",
  "Name": "Log Services Collection",
  "Description": "Collection of Log Services for this System",
  "Members@odata.count": 2,
  "Members": [
    {
      "@odata.id": "/redfish/v1/Systems/{device-guid}/LogServices/EventLog"
    },
    {
      "@odata.id": "/redfish/v1/Systems/{device-guid}/LogServices/AuditLog"
    }
  ]
}
```

### GET /redfish/v1/Systems/{device-guid}/PCIeDevices - PCIe Devices Collection Endpoint

- **Description**: Retrieves the collection of PCIe devices for the system
- **WS-Man Operations**:
  - `CIM_PCIDevice.Enumerate()` - PCIe device enumeration
  - `CIM_SystemDevice.Pull()` - System device associations
  - `CIM_PCIController.Pull()` - PCI controller information

| Property Name | Category | CIM Object |
|:--------------|:---------|:-----------|
| Members.@odata.id | Collection | CIM_PCIDevice.DeviceID |
| Members@odata.count | Collection | CIM_PCIDevice.Enumerate().Count |
| Name | Collection | Static: "PCIe Devices Collection" |
| Description | Collection | Static: "Collection of PCIe Devices for this System" |

**Example Response Structure:**
```json
{
  "@odata.type": "#PCIeDeviceCollection.PCIeDeviceCollection",
  "@odata.id": "/redfish/v1/Systems/{device-guid}/PCIeDevices",
  "Name": "PCIe Devices Collection",
  "Description": "Collection of PCIe Devices for this System",
  "Members@odata.count": 3,
  "Members": [
    {
      "@odata.id": "/redfish/v1/Systems/{device-guid}/PCIeDevices/PCIeDevice0"
    },
    {
      "@odata.id": "/redfish/v1/Systems/{device-guid}/PCIeDevices/PCIeDevice1"
    },
    {
      "@odata.id": "/redfish/v1/Systems/{device-guid}/PCIeDevices/PCIeDevice2"
    }
  ]
}
```

### GET /redfish/v1/Systems/{device-guid}/PCIeFunctions - PCIe Functions Collection Endpoint

- **Description**: Retrieves the collection of PCIe functions for the system
- **WS-Man Operations**:
  - `CIM_PCIDevice.Pull()` - PCIe device function information
  - `CIM_DeviceSAPImplementation.Pull()` - Device service access point implementation
  - `CIM_PCIController.Pull()` - PCI controller function mapping

| Property Name | Category | CIM Object |
|:--------------|:---------|:-----------|
| Members.@odata.id | Collection | CIM_PCIDevice.DeviceID + Function |
| Members@odata.count | Collection | CIM_PCIDevice.Pull().Functions.Count |
| Name | Collection | Static: "PCIe Functions Collection" |
| Description | Collection | Static: "Collection of PCIe Functions for this System" |

**Example Response Structure:**
```json
{
  "@odata.type": "#PCIeFunctionCollection.PCIeFunctionCollection",
  "@odata.id": "/redfish/v1/Systems/{device-guid}/PCIeFunctions",
  "Name": "PCIe Functions Collection",
  "Description": "Collection of PCIe Functions for this System",
  "Members@odata.count": 5,
  "Members": [
    {
      "@odata.id": "/redfish/v1/Systems/{device-guid}/PCIeFunctions/PCIeFunction0"
    },
    {
      "@odata.id": "/redfish/v1/Systems/{device-guid}/PCIeFunctions/PCIeFunction1"
    },
    {
      "@odata.id": "/redfish/v1/Systems/{device-guid}/PCIeFunctions/PCIeFunction2"
    },
    {
      "@odata.id": "/redfish/v1/Systems/{device-guid}/PCIeFunctions/PCIeFunction3"
    },
    {
      "@odata.id": "/redfish/v1/Systems/{device-guid}/PCIeFunctions/PCIeFunction4"
    }
  ]
}
```

### GET /redfish/v1/Systems/{device-guid}/GraphicsControllers - Graphics Controllers Collection Endpoint

- **Description**: Retrieves the collection of graphics controllers for the system
- **WS-Man Operations**:
  - `CIM_VideoController.Enumerate()` - Video controller enumeration
  - `CIM_DisplayController.Pull()` - Display controller information
  - `CIM_PCIDevice.Pull()` - Graphics-specific PCI devices

| Property Name | Category | CIM Object |
|:--------------|:---------|:-----------|
| Members.@odata.id | Collection | CIM_VideoController.DeviceID |
| Members@odata.count | Collection | CIM_VideoController.Enumerate().Count |
| Name | Collection | Static: "Graphics Controllers Collection" |
| Description | Collection | Static: "Collection of Graphics Controllers for this System" |

**Example Response Structure:**
```json
{
  "@odata.type": "#GraphicsControllerCollection.GraphicsControllerCollection",
  "@odata.id": "/redfish/v1/Systems/{device-guid}/GraphicsControllers",
  "Name": "Graphics Controllers Collection",
  "Description": "Collection of Graphics Controllers for this System",
  "Members@odata.count": 1,
  "Members": [
    {
      "@odata.id": "/redfish/v1/Systems/{device-guid}/GraphicsControllers/GraphicsController0"
    }
  ]
}
```

### GET /redfish/v1/Systems/{device-guid}/FabricAdapters - Fabric Adapters Collection Endpoint

- **Description**: Retrieves the collection of fabric adapters for the system
- **WS-Man Operations**:
  - `CIM_NetworkAdapter.Enumerate()` - Network adapter enumeration with fabric filtering
  - `CIM_FCPort.Pull()` - Fibre Channel port information
  - `CIM_InfiniBandPort.Pull()` - InfiniBand port information

| Property Name | Category | CIM Object |
|:--------------|:---------|:-----------|
| Members.@odata.id | Collection | CIM_NetworkAdapter.DeviceID (Fabric Type) |
| Members@odata.count | Collection | CIM_NetworkAdapter.Enumerate().FabricCount |
| Name | Collection | Static: "Fabric Adapters Collection" |
| Description | Collection | Static: "Collection of Fabric Adapters for this System" |

**Example Response Structure:**
```json
{
  "@odata.type": "#FabricAdapterCollection.FabricAdapterCollection",
  "@odata.id": "/redfish/v1/Systems/{device-guid}/FabricAdapters",
  "Name": "Fabric Adapters Collection",
  "Description": "Collection of Fabric Adapters for this System",
  "Members@odata.count": 1,
  "Members": [
    {
      "@odata.id": "/redfish/v1/Systems/{device-guid}/FabricAdapters/FabricAdapter0"
    }
  ]
}
```

### GET /redfish/v1/Systems/{device-guid}/Certificates - Certificates Collection Endpoint

- **Description**: Retrieves the collection of certificates for device identity and attestation
- **WS-Man Operations**:
  - `AMT_PublicKeyCertificate.Enumerate()` - Public key certificate enumeration
  - `CIM_CertificateAuthority.Pull()` - Certificate authority information
  - `AMT_TLSCredentialContext.Pull()` - TLS credential context

| Property Name | Category | CIM Object |
|:--------------|:---------|:-----------|
| Members.@odata.id | Collection | AMT_PublicKeyCertificate.InstanceID |
| Members@odata.count | Collection | AMT_PublicKeyCertificate.Enumerate().Count |
| Name | Collection | Static: "Certificates Collection" |
| Description | Collection | Static: "Collection of Certificates for this System" |

**Example Response Structure:**
```json
{
  "@odata.type": "#CertificateCollection.CertificateCollection",
  "@odata.id": "/redfish/v1/Systems/{device-guid}/Certificates",
  "Name": "Certificates Collection",
  "Description": "Collection of Certificates for this System",
  "Members@odata.count": 2,
  "Members": [
    {
      "@odata.id": "/redfish/v1/Systems/{device-guid}/Certificates/AMTCert"
    },
    {
      "@odata.id": "/redfish/v1/Systems/{device-guid}/Certificates/TPMCert"
    }
  ]
}
```

### GET /redfish/v1/Systems/{device-guid}/OperatingSystem - Operating System Information Endpoint

- **Description**: Retrieves operating system information for the system
- **WS-Man Operations**:
  - `CIM_OperatingSystem.Get()` - Operating system information
  - `CIM_ComputerSystem.Pull()` - Host system information
  - `AMT_EnvironmentDetectionSettingData.Get()` - Host detection settings

| Property Name | Category | CIM Object |
|:--------------|:---------|:-----------|
| Id | OS | Static: "OperatingSystem" |
| Name | OS | CIM_OperatingSystem.Name |
| Description | OS | CIM_OperatingSystem.Description |
| Type | OS | CIM_OperatingSystem.OSType |
| Version | OS | CIM_OperatingSystem.Version |
| VirtualMemoryInUse | OS | CIM_OperatingSystem.VirtualMemoryInUse |
| Kernel.Name | Kernel | CIM_OperatingSystem.KernelInfo |
| Kernel.Version | Kernel | CIM_OperatingSystem.Version |

**Example Response Structure:**
```json
{
  "@odata.type": "#OperatingSystem.v1_0_0.OperatingSystem",
  "@odata.id": "/redfish/v1/Systems/{device-guid}/OperatingSystem",
  "Id": "OperatingSystem",
  "Name": "Host Operating System",
  "Description": "Operating System running on this System",
  "Type": "Windows",
  "Version": "Microsoft Windows 10.0.19042",
  "VirtualMemoryInUse": 8589934592,
  "Kernel": {
    "Name": "Windows NT Kernel",
    "Version": "10.0.19042.1387"
  },
  "Status": {
    "State": "Enabled",
    "Health": "OK"
  },
  "Applications": {
    "@odata.id": "/redfish/v1/Systems/{device-guid}/OperatingSystem/Applications"
  },
  "ContainerEngines": {
    "@odata.id": "/redfish/v1/Systems/{device-guid}/OperatingSystem/ContainerEngines"
  }
}
```

### POST /redfish/v1/Systems/{device-guid}/Actions/ComputerSystem.Reset - System Actions

- **Description**: Performs reset operations on the computer system
- **WS-Man Operations**:
  - `CIM_PowerManagementService.RequestPowerStateChange()` - Power state change requests
  - `AMT_RemoteControlService.RemoteControl()` - Remote control operations
  - `CIM_BootService.SetBootConfigRole()` - Boot configuration for reset

| Property Name | Category | CIM Object |
|:--------------|:---------|:-----------|
| ResetType | Action | CIM_PowerManagementService.RequestedPowerState |
| target | Action | Static: URI Path |
| @Redfish.AllowableValues | Action | AMT_RemoteControlService.EnabledCapabilities |

**Supported Reset Types:**
- `On` - Power on the system
- `ForceOff` - Immediate power off
- `GracefulShutdown` - Graceful shutdown
- `GracefulRestart` - Graceful restart
- `ForceRestart` - Immediate restart
- `PowerCycle` - Power cycle operation

**Example Request Body:**
```json
{
  "ResetType": "GracefulRestart"
}
```

**Example Response:**
```json
{
  "@Message.ExtendedInfo": [
    {
      "MessageId": "Base.1.8.Success",
      "Message": "The request completed successfully.",
      "Severity": "OK"
    }
  ]
}
```

### Error Responses

Standard HTTP error responses are returned when operations fail:

- **400 Bad Request** - Invalid request parameters or malformed JSON
- **401 Unauthorized** - Authentication required or invalid credentials
- **403 Forbidden** - Insufficient privileges for the requested operation
- **404 Not Found** - Requested resource does not exist
- **405 Method Not Allowed** - HTTP method not supported for this resource
- **500 Internal Server Error** - Server-side error during processing
- **503 Service Unavailable** - Service temporarily unavailable

Example error response:
```json
{
  "error": {
    "code": "Base.1.8.GeneralError",
    "message": "A general error has occurred. See ExtendedInfo for more information.",
    "@Message.ExtendedInfo": [
      {
        "MessageId": "Base.1.8.PropertyMissing",
        "Message": "The property ResetType is a required property and must be included in the request.",
        "Severity": "Warning",
        "Resolution": "Ensure that the property is in the request body and has a valid value."
      }
    ]
  }
}
```