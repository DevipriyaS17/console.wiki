# Redfish Systems Resource

## Table of Contents

- [Category - Device-Specific](#category---device-specific)
- [Overview](#overview)
- [URIs - Supported](#uris---supported)
  - [Implementation Architecture](#implementation-architecture)
  - [GET /redfish/v1/Systems - Systems Collection Endpoint](#get-redfishv1systems---systems-collection-endpoint)
  - [GET /redfish/v1/Systems/{device-guid} - Individual System Endpoint](#get-redfishv1systemsdevice-guid---individual-system-endpoint)
  - [POST /redfish/v1/Systems/{device-guid}/Actions/ComputerSystem.Reset - System Reset Action](#post-redfishv1systemsdevice-guidactionscomputersystemreset---system-reset-action)
  - [GET /redfish/v1/Systems/{device-guid}/FirmwareInventory - Firmware Inventory Collection](#get-redfishv1systemsdevice-guidfirmwareinventory---firmware-inventory-collection)
  - [GET /redfish/v1/Systems/{device-guid}/FirmwareInventory/{firmwareId} - Individual Firmware Item](#get-redfishv1systemsdevice-guidfirmwareinventoryfirmwareid---individual-firmware-item)
  - [Status Indicators](#status-indicators)
- [URIs - Not Supported](#uris---not-supported)
- [URIs - To be Analysed](#uris---to-be-analysed)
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
  - [Error Responses](#error-responses)

## Overview

The Systems resource represents computer or system instances in the Redfish data model, providing comprehensive information about the software-visible resources and computing capabilities of managed devices. This resource is device-specific and handles the aggregation of processor, memory, storage, and network data from Intel Active Management Technology (AMT) enabled devices.

**Endpoint Overview:**
- **Systems Collection** - Retrieves all managed computer systems in the service
- **Individual System** - Provides detailed system information including hardware specs, power state, and boot configuration
- **System Reset Action** - Performs power operations like reset, power on/off, and graceful shutdown/restart
- **Firmware Inventory Collection** - Lists all firmware components installed on the system
- **Individual Firmware Item** - Shows detailed information about specific firmware components including version and status
- **Processors Collection** - Enumerates all CPU processors with specifications and capabilities
- **Memory Collection** - Lists physical memory modules with capacity and configuration details
- **Memory Domains Collection** - Provides memory topology and domain configuration information
- **Storage Collection** - Enumerates storage subsystems including drives and controllers
- **Simple Storage Collection** - Lists basic storage controllers with simple interface management
- **Ethernet Interfaces Collection** - Shows network interfaces with IP configuration and VLAN settings
- **Network Interfaces Collection** - Provides advanced network adapter management including WiFi endpoints
- **BIOS Configuration** - Accesses and manages BIOS settings and configuration parameters
- **Secure Boot Configuration** - Manages secure boot settings, certificates, and trusted platform module integration
- **Boot Options Collection** - Lists available boot devices and boot sequence configuration
- **Log Services Collection** - Provides access to system logs including audit and message logs
- **PCIe Devices Collection** - Enumerates PCIe devices with slot mapping and device information
- **PCIe Functions Collection** - Lists PCIe device functions with configuration space access
- **Graphics Controllers Collection** - Shows graphics and video controllers with display configuration
- **Fabric Adapters Collection** - Lists high-speed fabric adapters like InfiniBand and Fibre Channel
- **Certificates Collection** - Manages system certificates for device identity and attestation
- **Operating System Information** - Provides host operating system details including version and kernel information

## URIs - Supported

This section lists the Redfish Systems URIs that are currently supported and implemented by the DMT console application.

### Implementation Architecture

The implemented endpoints follow a consistent architecture pattern:

1. **Repository Layer**: Database operations for device lookup via `uc.repo.GetByID()`
2. **WS-Man Client Setup**: Device communication setup via `uc.device.SetupWsmanClient()`
3. **WS-Man Operations**: CIM/AMT-specific operations through the device client
4. **Data Transformation**: Entity to DTO conversion for API responses
5. **Error Handling**: Consistent error propagation and logging

**Integration Patterns:**
- **System Collection**: Database-only operation for device enumeration
- **System Instance**: WS-Man client + multiple CIM operations for comprehensive system data
- **Power Actions**: WS-Man client + power management service calls with validation
- **Firmware Inventory**: WS-Man client + AMT software identity operations

### GET /redfish/v1/Systems - Systems Collection Endpoint

- **Description**: Retrieves the collection of computer systems managed by this service
- **Parameters**: None
- **Use Case**: `devices.Get()` - Device collection retrieval

#### Property Mapping

| Property Name | Category | CIM Object | Use Case Name | Status |
|:--------------|:---------|:-----------|:--------------|:-------|
| @odata.type | Collection | Static: "#ComputerSystemCollection.ComputerSystemCollection" | N/A (Static) | ✅ Can be supported |
| @odata.id | Collection | Static: "/redfish/v1/Systems" | N/A (Static) | ✅ Can be supported |
| Name | Collection | Static: "Computer System Collection" | N/A (Static) | ✅ Can be supported |
| Description | Collection | Static: "Collection of Computer Systems" | N/A (Static) | ✅ Can be supported |
| Members@odata.count | Collection | Device count from database | devices.Get() | ✅ Can be supported |
| Members | Collection | Array of device references | devices.Get() | ✅ Can be supported |
| Members.@odata.id | Collection | "/redfish/v1/Systems/{device-guid}" | devices.Get() | ✅ Can be supported |

**Redfish Specification**: [ComputerSystemCollection Schema](https://redfish.dmtf.org/schemas/v1/ComputerSystemCollection.json)

### GET /redfish/v1/Systems/{device-guid} - Individual System Endpoint

- **Description**: Retrieves detailed information about a specific computer system
- **Parameters**:
  - `device-guid` (path): The unique identifier of the device/system
- **Use Case**: `devices.GetByID()` and `devices.GetPowerState()` - Individual device information with power state

#### Property Mapping

| Property Name | Category | CIM Object | Use Case Name | Status |
|:--------------|:---------|:-----------|:--------------|:-------|
| @odata.type | System | Static: "#ComputerSystem.v1_5_0.ComputerSystem" | N/A (Static) | ✅ Can be supported |
| @odata.id | System | Static: "/redfish/v1/Systems/{device-guid}" | N/A (Static) | ✅ Can be supported |
| Id | System | Device GUID from database | devices.GetByID() | ✅ Can be supported |
| Name | System | CIM_ComputerSystem.Name | devices.GetByID() | ✅ Can be supported |
| Description | System | CIM_ComputerSystem.Description | devices.GetByID() | ✅ Can be supported |
| SystemType | System | Static: "Physical" | N/A (Static) | ✅ Can be supported |
| AssetTag | System | CIM_ComputerSystem.AssetTag | devices.GetByID() | ⚠️ AMT Limitation |
| Manufacturer | System | CIM_ComputerSystem.Manufacturer | devices.GetByID() | ✅ Can be supported |
| Model | System | CIM_ComputerSystem.Model | devices.GetByID() | ✅ Can be supported |
| SerialNumber | System | CIM_ComputerSystem.SerialNumber | devices.GetByID() | ✅ Can be supported |
| PartNumber | System | CIM_ComputerSystem.PartNumber | devices.GetByID() | ⚠️ AMT Limitation |
| UUID | System | CIM_ComputerSystem.UUID | devices.GetByID() | ✅ Can be supported |
| HostName | System | CIM_ComputerSystem.DNSHostName | devices.GetByID() | ✅ Can be supported |
| PowerState | Power | CIM_AssociatedPowerManagementService.PowerState | devices.GetPowerState() | ✅ Can be supported |
| BiosVersion | BIOS | CIM_BIOSElement.Version | devices.GetByID() | ✅ Can be supported |
| ProcessorSummary.Count | Processor | CIM_Processor.Enumerate().Count | devices.GetByID() | ✅ Can be supported |
| ProcessorSummary.Model | Processor | CIM_Processor.Family | devices.GetByID() | ✅ Can be supported |
| MemorySummary.TotalSystemMemoryGiB | Memory | CIM_PhysicalMemory.TotalWidth | devices.GetByID() | ✅ Can be supported |
| Status.State | Status | CIM_ComputerSystem.EnabledState | devices.GetByID() | ✅ Can be supported |
| Status.Health | Status | CIM_ComputerSystem.HealthState | devices.GetByID() | ✅ Can be supported |
| Boot.BootSourceOverrideEnabled | Boot | AMT_BootSettingData.BootSourceOverrideEnabled | devices.GetByID() | ✅ Can be supported |
| Boot.BootSourceOverrideTarget | Boot | AMT_BootSettingData.BootSourceOverrideTarget | devices.GetByID() | ✅ Can be supported |
| Boot.UefiTargetBootSourceOverride | Boot | AMT_BootSettingData.UefiTargetBootSourceOverride | devices.GetByID() | ⚠️ AMT Limitation |
| Actions | Actions | Static action references | N/A (Static) | ✅ Can be supported |
| Links.Chassis | Links | CIM_SystemPackaging.Antecedent | devices.GetByID() | ❌ Not applicable |
| Links.ManagedBy | Links | CIM_ServiceAccessPoint.SystemElement | devices.GetByID() | ✅ Can be supported |

**Redfish Specification**: [ComputerSystem Schema](https://redfish.dmtf.org/schemas/v1/ComputerSystem.json)

### POST /redfish/v1/Systems/{device-guid}/Actions/ComputerSystem.Reset - System Reset Action

- **Description**: Performs reset operations on the computer system
- **Parameters**:
  - `device-guid` (path): The unique identifier of the device/system
  - `ResetType` (body): Type of reset operation (On, ForceOff, ForceRestart, PowerCycle)
- **Use Case**: `devices.SendPowerAction()` - Power management operations

#### Property Mapping

| Property Name | Category | CIM Object | Use Case Name | Status |
|:--------------|:---------|:-----------|:--------------|:-------|
| ResetType | Action | CIM_PowerManagementService.RequestedPowerState | devices.SendPowerAction() | ✅ Can be supported |
| ResetType: "On" | Power | CIM_PowerManagementService.PowerOn | devices.SendPowerAction() | ✅ Can be supported |
| ResetType: "ForceOff" | Power | CIM_PowerManagementService.PowerOff | devices.SendPowerAction() | ✅ Can be supported |
| ResetType: "ForceRestart" | Power | CIM_PowerManagementService.PowerCycle | devices.SendPowerAction() | ✅ Can be supported |
| ResetType: "PowerCycle" | Power | CIM_PowerManagementService.PowerCycle | devices.SendPowerAction() | ✅ Can be supported |
| ResetType: "GracefulShutdown" | Power | AMT_RemoteControlService.RequestSystemStateChange | devices.SendPowerAction() | ✅ Can be supported |
| ResetType: "GracefulRestart" | Power | AMT_RemoteControlService.RequestSystemStateChange | devices.SendPowerAction() | ✅ Can be supported |
| @Redfish.AllowableValues | Action | Static list of supported reset types | N/A (Static) | ✅ Can be supported |

**Redfish Specification**: [ComputerSystem Schema - Reset Action](https://redfish.dmtf.org/schemas/v1/ComputerSystem.json)

### GET /redfish/v1/Systems/{device-guid}/FirmwareInventory - Firmware Inventory Collection

- **Description**: Retrieves the collection of firmware components for the system
- **Parameters**:
  - `device-guid` (path): The unique identifier of the device/system
- **Use Case**: `devices.GetVersion()` and `devices.GetHardwareInfo()` - Firmware and version information

#### Property Mapping

| Property Name | Category | CIM Object | Use Case Name | Status |
|:--------------|:---------|:-----------|:--------------|:-------|
| @odata.type | Collection | Static: "#SoftwareInventoryCollection.SoftwareInventoryCollection" | N/A (Static) | ✅ Can be supported |
| @odata.id | Collection | Static: "/redfish/v1/Systems/{device-guid}/FirmwareInventory" | N/A (Static) | ✅ Can be supported |
| Name | Collection | Static: "Firmware Inventory Collection" | N/A (Static) | ✅ Can be supported |
| Description | Collection | Static: "Collection of Firmware for this System" | N/A (Static) | ✅ Can be supported |
| Members@odata.count | Collection | AMT_SoftwareIdentity.Enumerate().Count | devices.GetVersion() | ✅ Can be supported |
| Members | Collection | Array of firmware component references | devices.GetVersion() | ✅ Can be supported |
| Members.@odata.id | Collection | "/redfish/v1/Systems/{device-guid}/FirmwareInventory/{id}" | devices.GetVersion() | ✅ Can be supported |

**Redfish Specification**: [SoftwareInventoryCollection Schema](https://redfish.dmtf.org/schemas/v1/SoftwareInventoryCollection.json)

### GET /redfish/v1/Systems/{device-guid}/FirmwareInventory/{firmwareId} - Individual Firmware Item

- **Description**: Retrieves detailed information about a specific firmware component
- **Parameters**:
  - `device-guid` (path): The unique identifier of the device/system
  - `firmwareId` (path): The unique identifier of the firmware component
- **Use Case**: `devices.GetVersion()` and `devices.GetHardwareInfo()` - Specific firmware component details

#### Property Mapping

| Property Name | Category | CIM Object | Use Case Name | Status |
|:--------------|:---------|:-----------|:--------------|:-------|
| @odata.type | Firmware | Static: "#SoftwareInventory.v1_1_0.SoftwareInventory" | N/A (Static) | ✅ Can be supported |
| @odata.id | Firmware | Static: "/redfish/v1/Systems/{device-guid}/FirmwareInventory/{id}" | N/A (Static) | ✅ Can be supported |
| Id | Firmware | AMT_SoftwareIdentity.InstanceID | devices.GetVersion() | ✅ Can be supported |
| Name | Firmware | AMT_SoftwareIdentity.ElementName | devices.GetVersion() | ✅ Can be supported |
| Description | Firmware | AMT_SoftwareIdentity.Description | devices.GetVersion() | ✅ Can be supported |
| Version | Firmware | AMT_SoftwareIdentity.VersionString | devices.GetVersion() | ✅ Can be supported |
| Updateable | Firmware | AMT_SoftwareIdentity.IsEntity | devices.GetVersion() | ✅ Can be supported |
| Status.State | Status | AMT_SoftwareIdentity.HealthState | devices.GetVersion() | ✅ Can be supported |
| Status.Health | Status | AMT_SoftwareIdentity.OperationalStatus | devices.GetVersion() | ✅ Can be supported |
| Manufacturer | Firmware | AMT_SoftwareIdentity.Manufacturer | devices.GetHardwareInfo() | ⚠️ AMT Limitation |
| ReleaseDate | Firmware | AMT_SoftwareIdentity.ReleaseDate | devices.GetVersion() | ⚠️ AMT Limitation |
| SoftwareId | Firmware | AMT_SoftwareIdentity.SoftwareElementID | devices.GetVersion() | ✅ Can be supported |
| LowestSupportedVersion | Firmware | AMT_SoftwareIdentity.MinimumVersion | devices.GetVersion() | ❌ Not applicable |
| UefiDevicePaths | Firmware | CIM_SoftwareElement.DevicePath | devices.GetHardwareInfo() | ❌ Not applicable |

**Redfish Specification**: [SoftwareInventory Schema](https://redfish.dmtf.org/schemas/v1/SoftwareInventory.json)

### Status Indicators

The property mapping tables use the following status indicators:

- **✅ Can be supported**: Property can be fully implemented and supported through the DMT console application
- **⚠️ AMT Limitation**: Property has limitations due to Intel AMT capabilities or WS-Man CIM implementation constraints
- **❌ Not applicable**: Property is not applicable or cannot be supported in the current AMT architecture

## URIs - Not Supported

This section lists the Redfish Systems URIs that are not currently supported but may be considered for future implementation.

## URIs - To be Analysed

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

**Redfish Specification**: [ProcessorCollection Schema](https://redfish.dmtf.org/schemas/v1/ProcessorCollection.json)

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

**Redfish Specification**: [MemoryCollection Schema](https://redfish.dmtf.org/schemas/v1/MemoryCollection.json)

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

**Redfish Specification**: [MemoryDomainCollection Schema](https://redfish.dmtf.org/schemas/v1/MemoryDomainCollection.json)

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

**Redfish Specification**: [StorageCollection Schema](https://redfish.dmtf.org/schemas/v1/StorageCollection.json)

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

**Redfish Specification**: [SimpleStorageCollection Schema](https://redfish.dmtf.org/schemas/v1/SimpleStorageCollection.json)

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

**Redfish Specification**: [EthernetInterfaceCollection Schema](https://redfish.dmtf.org/schemas/v1/EthernetInterfaceCollection.json)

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

**Redfish Specification**: [NetworkInterfaceCollection Schema](https://redfish.dmtf.org/schemas/v1/NetworkInterfaceCollection.json)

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

**Redfish Specification**: [Bios Schema](https://redfish.dmtf.org/schemas/v1/Bios.json)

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

**Redfish Specification**: [SecureBoot Schema](https://redfish.dmtf.org/schemas/v1/SecureBoot.json)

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

**Redfish Specification**: [BootOptionCollection Schema](https://redfish.dmtf.org/schemas/v1/BootOptionCollection.json)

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

**Redfish Specification**: [LogServiceCollection Schema](https://redfish.dmtf.org/schemas/v1/LogServiceCollection.json)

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

**Redfish Specification**: [PCIeDeviceCollection Schema](https://redfish.dmtf.org/schemas/v1/PCIeDeviceCollection.json)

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

**Redfish Specification**: [PCIeFunctionCollection Schema](https://redfish.dmtf.org/schemas/v1/PCIeFunctionCollection.json)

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

**Redfish Specification**: [GraphicsControllerCollection Schema](https://redfish.dmtf.org/schemas/v1/GraphicsControllerCollection.json)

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

**Redfish Specification**: [FabricAdapterCollection Schema](https://redfish.dmtf.org/schemas/v1/FabricAdapterCollection.json)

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

**Redfish Specification**: [CertificateCollection Schema](https://redfish.dmtf.org/schemas/v1/CertificateCollection.json)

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

**Redfish Specification**: [OperatingSystem Schema](https://redfish.dmtf.org/schemas/v1/OperatingSystem.json)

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



