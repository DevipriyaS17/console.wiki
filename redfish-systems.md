# Redfish Systems Resource

## Table of Contents

- [Overview](#overview)
  - [References](#references)
- [Implementation Guidelines](#implementation-guidelines)
- [URIs - Supported](#uris---supported)
  - [Status Indicators](#status-indicators)
  - [GET /redfish/v1/Systems - Systems Collection Endpoint](#get-redfishv1systems---systems-collection-endpoint)
  - [GET /redfish/v1/Systems/{device-guid} - Individual System Endpoint](#get-redfishv1systemsdevice-guid---individual-system-endpoint)
  - [POST /redfish/v1/Systems/{device-guid}/Actions/ComputerSystem.Reset - System Reset Action](#post-redfishv1systemsdevice-guidactionscomputersystemreset---system-reset-action)
  - [GET /redfish/v1/Systems/{device-guid}/FirmwareInventory - Firmware Inventory Collection](#get-redfishv1systemsdevice-guidfirmwareinventory---firmware-inventory-collection)
  - [GET /redfish/v1/Systems/{device-guid}/FirmwareInventory/{firmwareId} - Individual Firmware Item](#get-redfishv1systemsdevice-guidfirmwareinventoryfirmwareid---individual-firmware-item)
  - [GET /redfish/v1/Systems/{device-guid}/Bios - BIOS Configuration Endpoint](#get-redfishv1systemsdevice-guidbios---bios-configuration-endpoint)
  - [PATCH /redfish/v1/Systems/{device-guid}/Bios - BIOS Configuration Update](#patch-redfishv1systemsdevice-guidbios---bios-configuration-update)
  - [POST /redfish/v1/Systems/{SystemId}/Bios/Actions/Bios.ResetBios - BIOS Reset Action](#post-redfishv1systemssystemidbiosaactionsbiosresetbios---bios-reset-action)
  - [GET /redfish/v1/Systems/{device-guid}/Oem/Intel/PowerState - Intel OEM Power State](#get-redfishv1systemsdevice-guidoemintelpowepower-state---intel-oem-power-state)
  - [GET /redfish/v1/Systems/{device-guid}/Oem/Intel/PowerCapabilities - Intel OEM Power Capabilities](#get-redfishv1systemsdevice-guidoemintelpowepower-capabilities---intel-oem-power-capabilities)
- [URIs - Not Supported](#uris---not-supported)
- [URIs - To be Analysed](#uris---to-be-analysed)
  - [GET /redfish/v1/Systems/{device-guid}/Processors - Processors Collection Endpoint](#get-redfishv1systemsdevice-guidprocessors---processors-collection-endpoint)
  - [GET /redfish/v1/Systems/{device-guid}/Memory - Memory Collection Endpoint](#get-redfishv1systemsdevice-guidmemory---memory-collection-endpoint)
  - [GET /redfish/v1/Systems/{device-guid}/MemoryDomains - Memory Domains Collection Endpoint](#get-redfishv1systemsdevice-guidmemorydomains---memory-domains-collection-endpoint)
  - [GET /redfish/v1/Systems/{device-guid}/Storage - Storage Collection Endpoint](#get-redfishv1systemsdevice-guidstorage---storage-collection-endpoint)
  - [GET /redfish/v1/Systems/{device-guid}/SimpleStorage - Simple Storage Collection Endpoint](#get-redfishv1systemsdevice-guidsimplestorage---simple-storage-collection-endpoint)
  - [GET /redfish/v1/Systems/{device-guid}/EthernetInterfaces - Ethernet Interfaces Collection Endpoint](#get-redfishv1systemsdevice-guidethernetinterfaces---ethernet-interfaces-collection-endpoint)
  - [GET /redfish/v1/Systems/{device-guid}/NetworkInterfaces - Network Interfaces Collection Endpoint](#get-redfishv1systemsdevice-guidnetworkinterfaces---network-interfaces-collection-endpoint)
  - [GET /redfish/v1/Systems/{device-guid}/SecureBoot - Secure Boot Configuration Endpoint](#get-redfishv1systemsdevice-guidsecureboot---secure-boot-configuration-endpoint)
  - [GET /redfish/v1/Systems/{device-guid}/BootOptions - Boot Options Collection Endpoint](#get-redfishv1systemsdevice-guidbootoptions---boot-options-collection-endpoint)
  - [GET /redfish/v1/Systems/{device-guid}/LogServices - Log Services Collection Endpoint](#get-redfishv1systemsdevice-guidlogservices---log-services-collection-endpoint)
  - [GET /redfish/v1/Systems/{device-guid}/PCIeDevices - PCIe Devices Collection Endpoint](#get-redfishv1systemsdevice-guidpciedevices---pcie-devices-collection-endpoint)
  - [GET /redfish/v1/Systems/{device-guid}/PCIeFunctions - PCIe Functions Collection Endpoint](#get-redfishv1systemsdevice-guidpciefunctions---pcie-functions-collection-endpoint)
  - [GET /redfish/v1/Systems/{device-guid}/GraphicsControllers - Graphics Controllers Collection Endpoint](#get-redfishv1systemsdevice-guidgraphicscontrollers---graphics-controllers-collection-endpoint)
  - [GET /redfish/v1/Systems/{device-guid}/FabricAdapters - Fabric Adapters Collection Endpoint](#get-redfishv1systemsdevice-guidfabricadapters---fabric-adapters-collection-endpoint)
  - [GET /redfish/v1/Systems/{device-guid}/USBControllers - USB Controllers Collection Endpoint](#get-redfishv1systemsdevice-guidusbcontrollers---usb-controllers-collection-endpoint)
  - [GET /redfish/v1/Systems/{device-guid}/VirtualMedia - Virtual Media Collection Endpoint](#get-redfishv1systemsdevice-guidvirtualmedia---virtual-media-collection-endpoint)
  - [POST /redfish/v1/Systems/{device-guid}/VirtualMedia/{VirtualMediaId}/Actions/VirtualMedia.InsertMedia - Insert Virtual Media Action](#post-redfishv1systemsdevice-guidvirtualmediavirtualmediaidactionsvirtualmediainsertmedia---insert-virtual-media-action)
  - [POST /redfish/v1/Systems/{device-guid}/VirtualMedia/{VirtualMediaId}/Actions/VirtualMedia.EjectMedia - Eject Virtual Media Action](#post-redfishv1systemsdevice-guidvirtualmediavirtualmediaidactionsvirtualmediaejectmedia---eject-virtual-media-action)
  - [GET /redfish/v1/Systems/{device-guid}/Memory/{MemoryId}/Actions/Memory.DisablePassphrase - Disable Memory Passphrase Action](#get-redfishv1systemsdevice-guidmemorymemoryidactionsmemory-disablepassphrase---disable-memory-passphrase-action)
  - [GET /redfish/v1/Systems/{device-guid}/Memory/{MemoryId}/Actions/Memory.SetPassphrase - Set Memory Passphrase Action](#get-redfishv1systemsdevice-guidmemorymemoryidactionsmemorysetpassphrase---set-memory-passphrase-action)
  - [GET /redfish/v1/Systems/{device-guid}/Memory/{MemoryId}/Actions/Memory.SecureEraseUnit - Secure Erase Memory Unit Action](#get-redfishv1systemsdevice-guidmemorymemoryidactionsmemory-secureeraseunit---secure-erase-memory-unit-action)
  - [GET /redfish/v1/Systems/{device-guid}/Storage/{StorageId}/Actions/Storage.SetEncryptionKey - Set Storage Encryption Key Action](#get-redfishv1systemsdevice-guidstoragestorageidactionsstoragesetencryptionkey---set-storage-encryption-key-action)
  - [GET /redfish/v1/Systems/{device-guid}/Processors/{ProcessorId}/OperatingConfigs - Processor Operating Configurations Collection](#get-redfishv1systemsdevice-guidprocessorsprocessoridoperatingconfigs---processor-operating-configurations-collection)
  - [GET /redfish/v1/Systems/{device-guid}/Memory/{MemoryId}/DeviceLog - Memory Device Log Service Endpoint](#get-redfishv1systemsdevice-guidmemorymemoryiddevicelog---memory-device-log-service-endpoint)
  - [GET /redfish/v1/Systems/{device-guid}/NetworkInterfaces/{NetworkInterfaceId}/NetworkDeviceFunctions - Network Device Functions Collection](#get-redfishv1systemsdevice-guidnetworkinterfacesnetworkinterfaceidnetworkdevicefunctions---network-device-functions-collection)
  - [GET /redfish/v1/Systems/{device-guid}/Boot/Certificates - Boot Certificates Collection Endpoint](#get-redfishv1systemsdevice-guidbootcertificates---boot-certificates-collection-endpoint)
  - [POST /redfish/v1/Systems/{device-guid}/Boot/Certificates/{CertificateId}/Actions/Certificate.Rekey - Rekey Boot Certificate Action](#post-redfishv1systemsdevice-guidbootcertificatescertificateidactionscertificaterekey---rekey-boot-certificate-action)
  - [GET /redfish/v1/Systems/{device-guid}/SecureBoot/SecureBootDatabases - Secure Boot Databases Collection Endpoint](#get-redfishv1systemsdevice-guidsecurebootsecurebootdatabases---secure-boot-databases-collection-endpoint)
  - [POST /redfish/v1/Systems/{device-guid}/SecureBoot/Actions/SecureBoot.ResetKeys - Reset Secure Boot Keys Action](#post-redfishv1systemsdevice-guidsecurebootactionssecurebootresetkeys---reset-secure-boot-keys-action)
  - [GET /redfish/v1/Systems/{device-guid}/Memory/{MemoryId}/Assembly - Memory Assembly Information Endpoint](#get-redfishv1systemsdevice-guidmemorymemoryidassembly---memory-assembly-information-endpoint)
  - [GET /redfish/v1/Systems/{device-guid}/Memory/{MemoryId}/EnvironmentMetrics - Memory Environment Metrics Endpoint](#get-redfishv1systemsdevice-guidmemorymemoryidenvironmentmetrics---memory-environment-metrics-endpoint)
  - [GET /redfish/v1/Systems/{device-guid}/Processors/{ProcessorId}/Assembly - Processor Assembly Information Endpoint](#get-redfishv1systemsdevice-guidprocessorsprocessoridassembly---processor-assembly-information-endpoint)
  - [GET /redfish/v1/Systems/{device-guid}/Processors/{ProcessorId}/EnvironmentMetrics - Processor Environment Metrics Endpoint](#get-redfishv1systemsdevice-guidprocessorsprocessoridenvironmentmetrics---processor-environment-metrics-endpoint)
  - [GET /redfish/v1/Systems/{device-guid}/PCIeDevices/{PCIeDeviceId}/Assembly - PCIe Device Assembly Information Endpoint](#get-redfishv1systemsdevice-guidpciedevicespciedeviceidassembly---pcie-device-assembly-information-endpoint)
  - [GET /redfish/v1/Systems/{device-guid}/PCIeDevices/{PCIeDeviceId}/EnvironmentMetrics - PCIe Device Environment Metrics Endpoint](#get-redfishv1systemsdevice-guidpciedevicespciedeviceidenvironmentmetrics---pcie-device-environment-metrics-endpoint)
  - [GET /redfish/v1/Systems/{device-guid}/Certificates - Certificates Collection Endpoint](#get-redfishv1systemsdevice-guidcertificates---certificates-collection-endpoint)
  - [GET /redfish/v1/Systems/{device-guid}/OperatingSystem - Operating System Information Endpoint](#get-redfishv1systemsdevice-guidoperatingsystem---operating-system-information-endpoint)
  - [Error Responses](#error-responses)
- [Property Support Summary](#property-support-summary)
  - [Properties with AMT Limitations](#properties-with-amt-limitations)
  - [Properties Not Applicable for AMT](#properties-not-applicable-for-amt)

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

### References

## Implementation Guidelines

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

## URIs - Supported

This section lists the Redfish Systems URIs that are currently supported and implemented by the DMT console application.

### Status Indicators

The property mapping tables use the following status indicators:

- **✅ Can be supported**: Property can be fully implemented and supported through the DMT console application
- **⚠️ AMT Limitation**: Property has limitations due to Intel AMT capabilities or WS-Man CIM implementation constraints
- **❌ Not applicable**: Property is not applicable for the kind of devices that are managed by DMT console

### GET /redfish/v1/Systems - Systems Collection Endpoint

- **Description**: Retrieves the collection of computer systems managed by this service
- **Parameters**: None
- **Use Case**: `devices.Get()` - Device collection retrieval

#### Property Mapping

| Property Name | Status | CIM Object | Use Case Name |
|:--------------|:-------|:-----------|:--------------|
| @odata.type | ✅ Can be supported | Static: "#ComputerSystemCollection.ComputerSystemCollection" | N/A (Static) |
| @odata.id | ✅ Can be supported | Static: "/redfish/v1/Systems" | N/A (Static) |
| Name | ✅ Can be supported | Static: "Computer System Collection" | N/A (Static) |
| Description | ✅ Can be supported | Static: "Collection of Computer Systems" | N/A (Static) |
| Members@odata.count | ✅ Can be supported | Device count from database | devices.Get() |
| Members | ✅ Can be supported | Array of device references | devices.Get() |
| Members.@odata.id | ✅ Can be supported | "/redfish/v1/Systems/{device-guid}" | devices.Get() |

### GET /redfish/v1/Systems/{device-guid} - Individual System Endpoint

- **Description**: Retrieves detailed information about a specific computer system
- **Parameters**:
  - `device-guid` (path): The unique identifier of the device/system
- **Use Case**: `devices.GetByID()` and `devices.GetPowerState()` - Individual device information with power state

#### Property Mapping

| Property Name | Status | CIM Object | Use Case Name |
|:--------------|:-------|:-----------|:--------------|
| @odata.type | ✅ Can be supported | Static: "#ComputerSystem.v1_5_0.ComputerSystem" | N/A (Static) |
| @odata.id | ✅ Can be supported | Static: "/redfish/v1/Systems/{device-guid}" | N/A (Static) |
| Id | ✅ Can be supported | Device GUID from database | devices.GetByID() |
| Name | ✅ Can be supported | CIM_ComputerSystem.Name | devices.GetByID() |
| Description | ✅ Can be supported | CIM_ComputerSystem.Description | devices.GetByID() |
| SystemType | ✅ Can be supported | Static: "Physical" | N/A (Static) |
| AssetTag | ⚠️ AMT Limitation | CIM_ComputerSystem.AssetTag | devices.GetByID() |
| Manufacturer | ✅ Can be supported | CIM_ComputerSystem.Manufacturer | devices.GetByID() |
| Model | ✅ Can be supported | CIM_ComputerSystem.Model | devices.GetByID() |
| SerialNumber | ✅ Can be supported | CIM_ComputerSystem.SerialNumber | devices.GetByID() |
| PartNumber | ⚠️ AMT Limitation | CIM_ComputerSystem.PartNumber | devices.GetByID() |
| UUID | ✅ Can be supported | CIM_ComputerSystem.UUID | devices.GetByID() |
| HostName | ✅ Can be supported | CIM_ComputerSystem.DNSHostName | devices.GetByID() |
| PowerState | ✅ Can be supported | CIM_AssociatedPowerManagementService.PowerState | devices.GetPowerState() |
| BiosVersion | ✅ Can be supported | CIM_BIOSElement.Version | devices.GetByID() |
| Bios | ✅ Can be supported | Link reference to BIOS configuration | N/A (Static) |
| ProcessorSummary.Count | ✅ Can be supported | CIM_Processor.Enumerate().Count | devices.GetByID() |
| ProcessorSummary.Model | ✅ Can be supported | CIM_Processor.Family | devices.GetByID() |
| MemorySummary.TotalSystemMemoryGiB | ✅ Can be supported | CIM_PhysicalMemory.TotalWidth | devices.GetByID() |
| MemorySummary.MemoryMirroring | ⚠️ AMT Limitation | N/A (Memory mirroring configuration not available) | N/A |
| MemorySummary.Status | ✅ Can be supported | CIM_PhysicalMemory.HealthState | devices.GetByID() |
| ProcessorSummary.LogicalProcessorCount | ✅ Can be supported | CIM_Processor.NumberOfEnabledCores | devices.GetByID() |
| ProcessorSummary.Status | ✅ Can be supported | CIM_Processor.HealthState | devices.GetByID() |
| ProcessorSummary.CoreCount | ✅ Can be supported | CIM_Processor.NumberOfEnabledCores | devices.GetByID() |
| Status.State | ✅ Can be supported | CIM_ComputerSystem.EnabledState | devices.GetByID() |
| Status.Health | ✅ Can be supported | CIM_ComputerSystem.HealthState | devices.GetByID() |
| Boot.BootSourceOverrideEnabled | ✅ Can be supported | AMT_BootSettingData.BootSourceOverrideEnabled | devices.GetByID() |
| Boot.BootSourceOverrideTarget | ✅ Can be supported | AMT_BootSettingData.BootSourceOverrideTarget | devices.GetByID() |
| Boot.BootSourceOverrideMode | ✅ Can be supported | AMT_BootSettingData.BootSourceOverrideMode | devices.GetByID() |
| Boot.UefiTargetBootSourceOverride | ⚠️ AMT Limitation | AMT_BootSettingData.UefiTargetBootSourceOverride | devices.GetByID() |
| Boot.BootOptions | ✅ Can be supported | Collection reference to CIM_BootSourceSetting | devices.GetBootOptions() |
| Boot.BootOrder | ✅ Can be supported | CIM_BootConfigSetting.BootOrder | devices.GetBootOrder() |
| Boot.BootNext | ⚠️ AMT Limitation | CIM_BootConfigSetting.BootNext | devices.GetBootOrder() |
| BootProgress.LastBootTimeSeconds | ❌ Not applicable | N/A (Boot progress not available in AMT) | N/A |
| BootProgress.LastState | ❌ Not applicable | N/A (Boot progress not available in AMT) | N/A |
| BootProgress.LastStateTime | ❌ Not applicable | N/A (Boot progress not available in AMT) | N/A |
| Certificates | ✅ Can be supported | Collection reference to AMT_PublicKeyCertificate | devices.GetCertificates() |
| EthernetInterfaces | ✅ Can be supported | Collection reference to ethernet interfaces | devices.GetEthernetInterfaces() |
| FabricAdapters | ❌ Not applicable | N/A (High-speed fabric adapters not supported) | N/A |
| GraphicalConsole.ConnectTypesSupported | ✅ Can be supported | CIM_KVMRedirectionSAP.ConnectTypesSupported | devices.GetKVMCapabilities() |
| GraphicalConsole.MaxConcurrentSessions | ✅ Can be supported | CIM_KVMRedirectionSAP.MaxConcurrentSessions | devices.GetKVMCapabilities() |
| GraphicalConsole.Port | ✅ Can be supported | CIM_KVMRedirectionSAP.Port | devices.GetKVMCapabilities() |
| GraphicalConsole.ServiceEnabled | ✅ Can be supported | CIM_KVMRedirectionSAP.EnabledState | devices.GetKVMCapabilities() |
| GraphicsControllers | ❌ Not applicable | N/A (Graphics controller details not available) | N/A |
| HostWatchdogTimer.FunctionEnabled | ⚠️ AMT Limitation | N/A (Watchdog timer details may be limited) | N/A |
| HostWatchdogTimer.Status | ⚠️ AMT Limitation | N/A (Watchdog timer details may be limited) | N/A |
| HostWatchdogTimer.TimeoutAction | ⚠️ AMT Limitation | N/A (Watchdog timer details may be limited) | N/A |
| HostWatchdogTimer.WarningAction | ⚠️ AMT Limitation | N/A (Watchdog timer details may be limited) | N/A |
| HostedServices.StorageServices | ✅ Can be supported | Collection reference to CIM_ServiceAvailableToElement | devices.GetStorageServices() |
| HostingRoles | ❌ Not applicable | N/A (Hosting roles not relevant for AMT endpoints) | N/A |
| IdlePowerSaver.Enabled | ⚠️ AMT Limitation | N/A (Power saving configuration may be limited) | N/A |
| IdlePowerSaver.EnterDwellTimeSeconds | ⚠️ AMT Limitation | N/A (Power saving configuration may be limited) | N/A |
| IdlePowerSaver.EnterUtilizationPercent | ⚠️ AMT Limitation | N/A (Power saving configuration may be limited) | N/A |
| IdlePowerSaver.ExitDwellTimeSeconds | ⚠️ AMT Limitation | N/A (Power saving configuration may be limited) | N/A |
| IdlePowerSaver.ExitUtilizationPercent | ⚠️ AMT Limitation | N/A (Power saving configuration may be limited) | N/A |
| IndicatorLED | ⚠️ AMT Limitation | N/A (LED control may be limited) | N/A |
| KeyManagement.KMIPCertificates | ✅ Can be supported | AMT_PublicKeyCertificate collection reference | devices.GetCertificates() |
| KeyManagement.KMIPServers | ✅ Can be supported | AMT_PublicKeyManagementService reference | devices.GetKeyManagement() |
| LastResetCause | ⚠️ AMT Limitation | N/A (Reset cause information may be limited) | N/A |
| LastResetTime | ⚠️ AMT Limitation | N/A (Reset timestamp may be limited) | N/A |
| LocationIndicatorActive | ⚠️ AMT Limitation | N/A (Location indicator control may be limited) | N/A |
| LogServices | ✅ Can be supported | Collection reference to AMT_AuditLog and AMT_MessageLog | devices.GetLogServices() |
| ManufacturingMode | ❌ Not applicable | N/A (Manufacturing mode not relevant for AMT) | N/A |
| Measurements | ❌ Not applicable | N/A (TPM measurements not supported in basic AMT) | N/A |
| Memory | ✅ Can be supported | Collection reference to CIM_PhysicalMemory | devices.GetMemory() |
| MemoryDomains | ❌ Not applicable | N/A (Memory domain topology not available) | N/A |
| NetworkInterfaces | ✅ Can be supported | Collection reference to network interfaces | devices.GetNetworkInterfaces() |
| Oem | ✅ Can be supported | Static Intel OEM extensions reference | N/A (Static) |
| OperatingSystem.Type | ⚠️ AMT Limitation | N/A (OS information may be limited) | N/A |
| OperatingSystem.Version | ⚠️ AMT Limitation | N/A (OS information may be limited) | N/A |
| PCIeDevices | ❌ Not applicable | N/A (PCIe device enumeration not available) | N/A |
| PCIeFunctions | ❌ Not applicable | N/A (PCIe function details not available) | N/A |
| PowerCycleDelaySeconds | ⚠️ AMT Limitation | N/A (Power cycle delay configuration may be limited) | N/A |
| PowerMode | ⚠️ AMT Limitation | N/A (Power mode settings may be limited) | N/A |
| PowerOffDelaySeconds | ⚠️ AMT Limitation | N/A (Power off delay configuration may be limited) | N/A |
| PowerOnDelaySeconds | ⚠️ AMT Limitation | N/A (Power on delay configuration may be limited) | N/A |
| PowerRestorePolicy | ⚠️ AMT Limitation | N/A (Power restore policy may be limited) | N/A |
| Processors | ✅ Can be supported | Collection reference to CIM_Processor | devices.GetProcessors() |
| Redundancy | ❌ Not applicable | N/A (Redundancy configurations not supported) | N/A |
| SKU | ⚠️ AMT Limitation | CIM_ComputerSystem.ElementName | devices.GetByID() |
| SecureBoot.SecureBootCurrentBoot | ⚠️ AMT Limitation | N/A (Secure boot information may be limited) | N/A |
| SecureBoot.SecureBootEnable | ⚠️ AMT Limitation | N/A (Secure boot information may be limited) | N/A |
| SerialConsole.ConnectTypesSupported | ⚠️ AMT Limitation | N/A (Serial console configuration may be limited) | N/A |
| SerialConsole.MaxConcurrentSessions | ⚠️ AMT Limitation | N/A (Serial console configuration may be limited) | N/A |
| SerialConsole.ServiceEnabled | ⚠️ AMT Limitation | N/A (Serial console configuration may be limited) | N/A |
| SimpleStorage | ✅ Can be supported | Collection reference to CIM_MediaAccessDevice | devices.GetSimpleStorage() |
| Storage | ✅ Can be supported | Collection reference to storage subsystems | devices.GetStorage() |
| SubModel | ⚠️ AMT Limitation | CIM_ComputerSystem.OtherIdentifyingInfo | devices.GetByID() |
| TrustedModules | ⚠️ AMT Limitation | N/A (TPM module information may be limited) | N/A |
| USBControllers | ❌ Not applicable | N/A (USB controller details not available) | N/A |
| VirtualMedia | ✅ Can be supported | AMT virtual media service reference | devices.GetVirtualMedia() |
| VirtualMediaConfig.ServiceEnabled | ✅ Can be supported | AMT virtual media configuration reference | devices.GetVirtualMediaConfig() |
| Actions | ✅ Can be supported | Static action references | N/A (Static) |
| Links.Chassis | ❌ Not applicable | CIM_SystemPackaging.Antecedent | devices.GetByID() |
| Links.ManagedBy | ✅ Can be supported | CIM_ComputerSystemPackage.SystemElement | devices.GetByID() |

### POST /redfish/v1/Systems/{device-guid}/Actions/ComputerSystem.Reset - System Reset Action

- **Description**: Performs reset operations on the computer system
- **Parameters**:
  - `device-guid` (path): The unique identifier of the device/system
  - `ResetType` (body): Type of reset operation (On, ForceOff, ForceRestart, PowerCycle)
- **Use Case**: `devices.SendPowerAction()` - Power management operations

#### Property Mapping

| Property Name | Status | CIM Object | Use Case Name |
|:--------------|:-------|:-----------|:--------------|
| ResetType | ✅ Can be supported | CIM_PowerManagementService.RequestedPowerState | devices.SendPowerAction() |
| ResetType: "On" | ✅ Can be supported | CIM_PowerManagementService.PowerOn | devices.SendPowerAction() |
| ResetType: "ForceOff" | ✅ Can be supported | CIM_PowerManagementService.PowerOff | devices.SendPowerAction() |
| ResetType: "ForceRestart" | ✅ Can be supported | CIM_PowerManagementService.PowerCycle | devices.SendPowerAction() |
| ResetType: "PowerCycle" | ✅ Can be supported | CIM_PowerManagementService.PowerCycle | devices.SendPowerAction() |
| ResetType: "GracefulShutdown" | ✅ Can be supported | IPS_PowerManagementService.RequestOSPowerSavingStateChange | devices.SendPowerAction() |
| ResetType: "GracefulRestart" | ✅ Can be supported | IPS_PowerManagementService.RequestOSPowerSavingStateChange | devices.SendPowerAction() |
| @Redfish.AllowableValues | ✅ Can be supported | Static list of supported reset types | N/A (Static) |

### GET /redfish/v1/Systems/{device-guid}/FirmwareInventory - Firmware Inventory Collection

- **Description**: Retrieves the collection of firmware components for the system
- **Parameters**:
  - `device-guid` (path): The unique identifier of the device/system
- **Use Case**: `devices.GetVersion()` and `devices.GetHardwareInfo()` - Firmware and version information

#### Property Mapping

| Property Name | Status | CIM Object | Use Case Name |
|:--------------|:-------|:-----------|:--------------|
| @odata.type | ✅ Can be supported | Static: "#SoftwareInventoryCollection.SoftwareInventoryCollection" | N/A (Static) |
| @odata.id | ✅ Can be supported | Static: "/redfish/v1/Systems/{device-guid}/FirmwareInventory" | N/A (Static) |
| Name | ✅ Can be supported | Static: "Firmware Inventory Collection" | N/A (Static) |
| Description | ✅ Can be supported | Static: "Collection of Firmware for this System" | N/A (Static) |
| Members\@odata.count | ✅ Can be supported | CIM_SoftwareIdentity.Enumerate().Count | devices.GetVersion() |
| Members | ✅ Can be supported | Array of firmware component references | devices.GetVersion() |
| Members\.\@odata.id | ✅ Can be supported | "/redfish/v1/Systems/{device-guid}/FirmwareInventory/{id}" | devices.GetVersion() |


### GET /redfish/v1/Systems/{device-guid}/FirmwareInventory/{firmwareId} - Individual Firmware Item

- **Description**: Retrieves detailed information about a specific firmware component
- **Parameters**:
  - `device-guid` (path): The unique identifier of the device/system
  - `firmwareId` (path): The unique identifier of the firmware component
- **Use Case**: `devices.GetVersion()` and `devices.GetHardwareInfo()` - Specific firmware component details

#### Property Mapping

| Property Name | Status | CIM Object | Use Case Name |
|:--------------|:-------|:-----------|:--------------|
| @odata.type | ✅ Can be supported | Static: "#SoftwareInventory.v1_1_0.SoftwareInventory" | N/A (Static) |
| @odata.id | ✅ Can be supported | Static: "/redfish/v1/Systems/{device-guid}/FirmwareInventory/{id}" | N/A (Static) |
| Id | ✅ Can be supported | CIM_SoftwareIdentity.InstanceID | devices.GetVersion() |
| Name | ✅ Can be supported | CIM_SoftwareIdentity.ElementName | devices.GetVersion() |
| Description | ✅ Can be supported | CIM_SoftwareIdentity.Description | devices.GetVersion() |
| Version | ✅ Can be supported | CIM_SoftwareIdentity.VersionString | devices.GetVersion() |
| Updateable | ✅ Can be supported | CIM_SoftwareIdentity.IsEntity | devices.GetVersion() |
| Status.State | ✅ Can be supported | CIM_SoftwareIdentity.HealthState | devices.GetVersion() |
| Status.Health | ✅ Can be supported | CIM_SoftwareIdentity.OperationalStatus | devices.GetVersion() |
| Manufacturer | ⚠️ AMT Limitation | CIM_SoftwareIdentity.Manufacturer | devices.GetHardwareInfo() |
| ReleaseDate | ⚠️ AMT Limitation | CIM_SoftwareIdentity.ReleaseDate | devices.GetVersion() |
| SoftwareId | ✅ Can be supported | CIM_SoftwareIdentity.SoftwareElementID | devices.GetVersion() |
| LowestSupportedVersion | ❌ Not applicable | CIM_SoftwareIdentity.MinimumVersion | devices.GetVersion() |
| UefiDevicePaths | ❌ Not applicable | CIM_SoftwareIdentity.DevicePath | devices.GetHardwareInfo() |

### GET /redfish/v1/Systems/{device-guid}/Bios - BIOS Configuration Endpoint

- **Description**: Retrieves BIOS configuration and settings for the system
- **Parameters**:
  - `device-guid` (path): The unique identifier of the device/system
- **Use Case**: `devices.GetBiosSettings()` - BIOS configuration and settings retrieval

#### Property Mapping

| Property Name | Status | CIM Object | Use Case Name |
|:--------------|:-------|:-----------|:--------------|
| @odata.type | ✅ Can be supported | Static: "#Bios.v1_1_0.Bios" | N/A (Static) |
| @odata.id | ✅ Can be supported | Static: "/redfish/v1/Systems/{device-guid}/Bios" | N/A (Static) |
| Id | ✅ Can be supported | Static: "BIOS" | N/A (Static) |
| Name | ✅ Can be supported | Static: "BIOS Configuration Current Settings" | N/A (Static) |
| Description | ✅ Can be supported | Static: "BIOS Configuration Current Settings" | N/A (Static) |
| AttributeRegistry | ✅ Can be supported | Static: "BiosAttributeRegistry.v1_0_0" | N/A (Static) |
| Attributes | ✅ Can be supported | CIM_BIOSElement.Characteristics | devices.GetBiosSettings() |

### PATCH /redfish/v1/Systems/{device-guid}/Bios - BIOS Configuration Update

- **Description**: Updates BIOS configuration and settings for the system
- **Parameters**:
  - `device-guid` (path): The unique identifier of the device/system
  - Request body: JSON object containing BIOS attributes to update
- **Use Case**: `devices.UpdateBiosSettings()` - BIOS configuration modification

#### Property Mapping

| Property Name | Status | CIM Object | Use Case Name |
|:--------------|:-------|:-----------|:--------------|
| Attributes | ✅ Can be supported | CIM_BIOSElement.Characteristics | devices.UpdateBiosSettings() |
| @Redfish.Settings | ✅ Can be supported | Static settings URI reference | N/A (Static) |

### POST /redfish/v1/Systems/{SystemId}/Bios/Actions/Bios.ResetBios - BIOS Reset Action

- **Description**: Resets BIOS configuration to factory defaults
- **Parameters**:
  - `SystemId` (path): The unique identifier of the system
- **Use Case**: `devices.ResetBiosToDefaults()` - BIOS factory reset operation

#### Property Mapping

| Property Name | Status | CIM Object | Use Case Name |
|:--------------|:-------|:-----------|:--------------|
| Action | ✅ Can be supported | Static: "#Bios.ResetBios" | N/A (Static) |
| target | ✅ Can be supported | Static: "/redfish/v1/Systems/{SystemId}/Bios/Actions/Bios.ResetBios" | N/A (Static) |

### GET /redfish/v1/Systems/{device-guid}/Oem/Intel/PowerState - Intel OEM Power State

- **Description**: Retrieves Intel-specific power state information for the system
- **Parameters**:
  - `device-guid` (path): The unique identifier of the device/system
- **Use Case**: `devices.GetPowerState()` - Intel OEM power state retrieval

#### Property Mapping

| Property Name | Status | CIM Object | Use Case Name |
|:--------------|:-------|:-----------|:--------------|
| @odata.type | ✅ Can be supported | Static: "#Intel.v1_0_0.PowerState" | N/A (Static) |
| @odata.id | ✅ Can be supported | Static: "/redfish/v1/Systems/{device-guid}/Oem/Intel/PowerState" | N/A (Static) |
| Id | ✅ Can be supported | Static: "PowerState" | N/A (Static) |
| Name | ✅ Can be supported | Static: "Intel Power State" | N/A (Static) |
| Description | ✅ Can be supported | Static: "Intel-specific Power State Information" | N/A (Static) |
| PowerState | ✅ Can be supported | CIM_AssociatedPowerManagementService.PowerState | devices.GetPowerState() |
| RequestedPowerState | ✅ Can be supported | CIM_PowerManagementService.RequestedPowerState | devices.GetPowerState() |
| PowerChangeSequence | ⚠️ AMT Limitation | CIM_AssociatedPowerManagementService.PowerChangeCapabilities | devices.GetPowerState() |

**Intel OEM Extension**: Intel-specific power state information

### GET /redfish/v1/Systems/{device-guid}/Oem/Intel/PowerCapabilities - Intel OEM Power Capabilities

- **Description**: Retrieves Intel-specific power management capabilities for the system
- **Parameters**:
  - `device-guid` (path): The unique identifier of the device/system
- **Use Case**: `devices.GetPowerCapabilities()` - Intel OEM power capabilities retrieval

#### Property Mapping

| Property Name | Status | CIM Object | Use Case Name |
|:--------------|:-------|:-----------|:--------------|
| @odata.type | ✅ Can be supported | Static: "#Intel.v1_0_0.PowerCapabilities" | N/A (Static) |
| @odata.id | ✅ Can be supported | Static: "/redfish/v1/Systems/{device-guid}/Oem/Intel/PowerCapabilities" | N/A (Static) |
| Id | ✅ Can be supported | Static: "PowerCapabilities" | N/A (Static) |
| Name | ✅ Can be supported | Static: "Intel Power Capabilities" | N/A (Static) |
| Description | ✅ Can be supported | Static: "Intel-specific Power Management Capabilities" | N/A (Static) |
| PowerLimitingEnabled | ⚠️ AMT Limitation | CIM_PowerManagementService.PowerManagementCapabilities | devices.GetPowerCapabilities() |
| MaxPowerConsumptionWatts | ⚠️ AMT Limitation | CIM_PowerManagementService.PowerCapabilities | devices.GetPowerCapabilities() |
| MinPowerConsumptionWatts | ⚠️ AMT Limitation | CIM_PowerManagementService.PowerCapabilities | devices.GetPowerCapabilities() |
| PowerCapLimitWatts | ⚠️ AMT Limitation | CIM_PowerManagementService.PowerCapabilities | devices.GetPowerCapabilities() |

**Intel OEM Extension**: Intel-specific power management capabilities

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
| Members\.\@odata.id | Collection | CIM_Processor.DeviceID |
| Members\@odata.count | Collection | CIM_Processor.Enumerate().Count |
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
| Members\.\@odata.id | Collection | CIM_PhysicalMemory.Tag |
| Members\@odata.count | Collection | CIM_PhysicalMemory.Enumerate().Count |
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
| Members\.\@odata.id | Collection | CIM_MemoryPool.PoolID |
| Members\@odata.count | Collection | CIM_MemoryPool.Enumerate().Count |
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
| Members\.\@odata.id | Collection | CIM_StorageExtent.ElementName |
| Members\@odata.count | Collection | CIM_StorageExtent.Enumerate().Count |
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
| Members\.\@odata.id | Collection | CIM_StorageController.ElementName |
| Members\@odata.count | Collection | CIM_StorageController.Enumerate().Count |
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
| Members\.\@odata.id | Collection | CIM_EthernetPort.DeviceID |
| Members\@odata.count | Collection | CIM_EthernetPort.Enumerate().Count |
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
| Members\.\@odata.id | Collection | CIM_NetworkAdapter.DeviceID |
| Members\@odata.count | Collection | CIM_NetworkAdapter.Enumerate().Count |
| Name | Collection | Static: "Network Interfaces Collection" |
| Description | Collection | Static: "Collection of Network Interfaces for this System" |

**Redfish Specification**: [NetworkInterfaceCollection Schema](https://redfish.dmtf.org/schemas/v1/NetworkInterfaceCollection.json)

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
| Members\.\@odata.id | Collection | AMT_BootSettingData.InstanceID |
| Members\@odata.count | Collection | AMT_BootSettingData.Enumerate().Count |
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
| Members\.\@odata.id | Collection | AMT_MessageLog.InstanceID |
| Members\@odata.count | Collection | AMT_MessageLog.Enumerate().Count |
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
| Members\.\@odata.id | Collection | CIM_PCIDevice.DeviceID |
| Members\@odata.count | Collection | CIM_PCIDevice.Enumerate().Count |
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
| Members\.\@odata.id | Collection | CIM_PCIDevice.DeviceID + Function |
| Members\@odata.count | Collection | CIM_PCIDevice.Pull().Functions.Count |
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
| Members\.\@odata.id | Collection | CIM_VideoController.DeviceID |
| Members\@odata.count | Collection | CIM_VideoController.Enumerate().Count |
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
| Members\.\@odata.id | Collection | CIM_NetworkAdapter.DeviceID (Fabric Type) |
| Members\@odata.count | Collection | CIM_NetworkAdapter.Enumerate().FabricCount |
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
  "Members\@odata.count": 1,
  "Members": [
    {
      "@odata.id": "/redfish/v1/Systems/{device-guid}/FabricAdapters/FabricAdapter0"
    }
  ]
}
```

### GET /redfish/v1/Systems/{device-guid}/USBControllers - USB Controllers Collection Endpoint

- **Description**: Retrieves the collection of USB controllers for the system
- **WS-Man Operations**:
  - `CIM_USBController.Enumerate()` - USB controller enumeration
  - `CIM_USBDevice.Pull()` - USB device information
  - `CIM_SystemDevice.Pull()` - USB controller system associations

| Property Name | Category | CIM Object |
|:--------------|:---------|:-----------|
| Members\.\@odata.id | Collection | CIM_USBController.DeviceID |
| Members\@odata.count | Collection | CIM_USBController.Enumerate().Count |
| Name | Collection | Static: "USB Controllers Collection" |
| Description | Collection | Static: "Collection of USB Controllers for this System" |

**Redfish Specification**: [USBControllerCollection Schema](https://redfish.dmtf.org/schemas/v1/USBControllerCollection.json)

### GET /redfish/v1/Systems/{device-guid}/VirtualMedia - Virtual Media Collection Endpoint

- **Description**: Retrieves the collection of virtual media devices for the system
- **WS-Man Operations**:
  - `AMT_RedirectionService.Get()` - Virtual media redirection service
  - `AMT_VirtualMediaSettings.Get()` - Virtual media settings
  - `CIM_MediaRedirectionService.Pull()` - Media redirection service information

| Property Name | Category | CIM Object |
|:--------------|:---------|:-----------|
| Members\.\@odata.id | Collection | AMT_VirtualMediaSettings.InstanceID |
| Members\@odata.count | Collection | AMT_VirtualMediaSettings.Enumerate().Count |
| Name | Collection | Static: "Virtual Media Collection" |
| Description | Collection | Static: "Collection of Virtual Media for this System" |

**Redfish Specification**: [VirtualMediaCollection Schema](https://redfish.dmtf.org/schemas/v1/VirtualMediaCollection.json)

### POST /redfish/v1/Systems/{device-guid}/VirtualMedia/{VirtualMediaId}/Actions/VirtualMedia.InsertMedia - Insert Virtual Media Action

- **Description**: Inserts virtual media for remote access and system management
- **WS-Man Operations**:
  - `AMT_VirtualMediaSettings.Put()` - Configure virtual media settings
  - `AMT_RedirectionService.RequestStateChange()` - Enable virtual media redirection
  - `CIM_MediaRedirectionService.StartRedirection()` - Start media redirection

| Property Name | Category | CIM Object |
|:--------------|:---------|:-----------|
| Image | Media | AMT_VirtualMediaSettings.MediaSourceURI |
| WriteProtected | Media | AMT_VirtualMediaSettings.WriteProtected |
| Inserted | Media | AMT_VirtualMediaSettings.Connected |
| UserName | Auth | AMT_VirtualMediaSettings.UserName |
| Password | Auth | AMT_VirtualMediaSettings.Password |

**Redfish Specification**: [VirtualMedia Insert Action](https://redfish.dmtf.org/schemas/v1/VirtualMedia.json#/components/schemas/VirtualMedia_InsertMedia)

### POST /redfish/v1/Systems/{device-guid}/VirtualMedia/{VirtualMediaId}/Actions/VirtualMedia.EjectMedia - Eject Virtual Media Action

- **Description**: Ejects virtual media to stop remote media access
- **WS-Man Operations**:
  - `AMT_VirtualMediaSettings.Put()` - Disable virtual media settings
  - `AMT_RedirectionService.RequestStateChange()` - Disable virtual media redirection
  - `CIM_MediaRedirectionService.StopRedirection()` - Stop media redirection

| Property Name | Category | CIM Object |
|:--------------|:---------|:-----------|
| MediaId | Media | AMT_VirtualMediaSettings.InstanceID |
| Inserted | Media | AMT_VirtualMediaSettings.Connected |

**Redfish Specification**: [VirtualMedia Eject Action](https://redfish.dmtf.org/schemas/v1/VirtualMedia.json#/components/schemas/VirtualMedia_EjectMedia)

### GET /redfish/v1/Systems/{device-guid}/Memory/{MemoryId}/Actions/Memory.DisablePassphrase - Disable Memory Passphrase Action

- **Description**: Disables passphrase security on memory devices that support encryption
- **WS-Man Operations**:
  - `CIM_PhysicalMemory.Put()` - Modify memory security settings
  - `CIM_MemoryController.RequestStateChange()` - Change memory controller state
  - `AMT_SecureMemory.DisableSecurity()` - Disable memory security features

| Property Name | Category | CIM Object |
|:--------------|:---------|:-----------|
| PassphraseId | Security | CIM_PhysicalMemory.SecurityID |
| RegionId | Security | CIM_PhysicalMemory.RegionID |

**Redfish Specification**: [Memory DisablePassphrase Action](https://redfish.dmtf.org/schemas/v1/Memory.json#/components/schemas/Memory_DisablePassphrase)

### GET /redfish/v1/Systems/{device-guid}/Memory/{MemoryId}/Actions/Memory.SetPassphrase - Set Memory Passphrase Action

- **Description**: Sets passphrase security on memory devices that support encryption
- **WS-Man Operations**:
  - `CIM_PhysicalMemory.Put()` - Configure memory security settings
  - `CIM_MemoryController.RequestStateChange()` - Enable security on memory controller
  - `AMT_SecureMemory.SetPassphrase()` - Configure memory security passphrase

| Property Name | Category | CIM Object |
|:--------------|:---------|:-----------|
| Passphrase | Security | CIM_PhysicalMemory.SecurityKey |
| PassphraseId | Security | CIM_PhysicalMemory.SecurityID |
| RegionId | Security | CIM_PhysicalMemory.RegionID |

**Redfish Specification**: [Memory SetPassphrase Action](https://redfish.dmtf.org/schemas/v1/Memory.json#/components/schemas/Memory_SetPassphrase)

### GET /redfish/v1/Systems/{device-guid}/Memory/{MemoryId}/Actions/Memory.SecureEraseUnit - Secure Erase Memory Unit Action

- **Description**: Performs secure erase operation on memory devices
- **WS-Man Operations**:
  - `CIM_PhysicalMemory.RequestStateChange()` - Request secure erase operation
  - `CIM_MemoryController.SecureErase()` - Execute secure erase on memory controller
  - `AMT_SecureMemory.SecureErase()` - AMT-specific secure erase functionality

| Property Name | Category | CIM Object |
|:--------------|:---------|:-----------|
| RegionId | Security | CIM_PhysicalMemory.RegionID |
| Passphrase | Security | CIM_PhysicalMemory.SecurityKey |

**Redfish Specification**: [Memory SecureEraseUnit Action](https://redfish.dmtf.org/schemas/v1/Memory.json#/components/schemas/Memory_SecureEraseUnit)

### GET /redfish/v1/Systems/{device-guid}/Storage/{StorageId}/Actions/Storage.SetEncryptionKey - Set Storage Encryption Key Action

- **Description**: Sets encryption key for storage subsystem security
- **WS-Man Operations**:
  - `CIM_StorageController.Put()` - Configure storage controller encryption
  - `CIM_StorageExtent.RequestStateChange()` - Enable storage extent encryption
  - `AMT_StorageService.SetEncryptionKey()` - Set encryption key through AMT

| Property Name | Category | CIM Object |
|:--------------|:---------|:-----------|
| EncryptionKey | Security | CIM_StorageController.EncryptionKey |
| KeyIdentifier | Security | CIM_StorageController.KeyID |

**Redfish Specification**: [Storage SetEncryptionKey Action](https://redfish.dmtf.org/schemas/v1/Storage.json#/components/schemas/Storage_SetEncryptionKey)

### GET /redfish/v1/Systems/{device-guid}/Processors/{ProcessorId}/OperatingConfigs - Processor Operating Configurations Collection

- **Description**: Retrieves the collection of operating configurations for processors
- **WS-Man Operations**:
  - `CIM_Processor.Get()` - Processor configuration information
  - `CIM_ProcessorCapabilities.Pull()` - Processor capability settings
  - `AMT_ProcessorSettings.Enumerate()` - AMT-specific processor configurations

| Property Name | Category | CIM Object |
|:--------------|:---------|:-----------|
| Members\.\@odata.id | Collection | CIM_Processor.InstanceID + ConfigID |
| Members\@odata.count | Collection | CIM_ProcessorCapabilities.Configurations.Count |
| Name | Collection | Static: "Processor Operating Configurations" |
| Description | Collection | Static: "Operating Configuration options for this Processor" |

**Redfish Specification**: [OperatingConfigCollection Schema](https://redfish.dmtf.org/schemas/v1/OperatingConfigCollection.json)

### GET /redfish/v1/Systems/{device-guid}/Memory/{MemoryId}/DeviceLog - Memory Device Log Service Endpoint

- **Description**: Retrieves device log service for memory modules
- **WS-Man Operations**:
  - `CIM_PhysicalMemory.Get()` - Memory device information
  - `CIM_LogEntry.Enumerate()` - Memory-specific log entries
  - `AMT_MessageLog.Pull()` - AMT message log for memory events

| Property Name | Category | CIM Object |
|:--------------|:---------|:-----------|
| Id | Service | Static: "DeviceLog" |
| Name | Service | Static: "Memory Device Log Service" |
| Description | Service | Static: "Log Service for Memory Device Events" |
| Entries | Service | CIM_LogEntry collection reference |

**Redfish Specification**: [LogService Schema](https://redfish.dmtf.org/schemas/v1/LogService.json)

### GET /redfish/v1/Systems/{device-guid}/NetworkInterfaces/{NetworkInterfaceId}/NetworkDeviceFunctions - Network Device Functions Collection

- **Description**: Retrieves the collection of network device functions for network interfaces
- **WS-Man Operations**:
  - `CIM_NetworkAdapter.Get()` - Network adapter function information
  - `CIM_EthernetPort.Pull()` - Ethernet port device functions
  - `AMT_EthernetPortSettings.Pull()` - AMT-specific network device function settings

| Property Name | Category | CIM Object |
|:--------------|:---------|:-----------|
| Members\.\@odata.id | Collection | CIM_NetworkAdapter.DeviceID + FunctionID |
| Members\@odata.count | Collection | CIM_NetworkAdapter.Functions.Count |
| Name | Collection | Static: "Network Device Functions Collection" |
| Description | Collection | Static: "Collection of Network Device Functions" |

**Redfish Specification**: [NetworkDeviceFunctionCollection Schema](https://redfish.dmtf.org/schemas/v1/NetworkDeviceFunctionCollection.json)

### GET /redfish/v1/Systems/{device-guid}/Boot/Certificates - Boot Certificates Collection Endpoint

- **Description**: Retrieves the collection of certificates used for secure boot validation
- **WS-Man Operations**:
  - `AMT_PublicKeyCertificate.Enumerate()` - Boot certificate enumeration
  - `CIM_UEFISecureBoot.Get()` - UEFI secure boot certificate information
  - `AMT_TLSCredentialContext.Pull()` - Boot-related TLS credentials

| Property Name | Category | CIM Object |
|:--------------|:---------|:-----------|
| Members\.\@odata.id | Collection | AMT_PublicKeyCertificate.InstanceID (Boot Type) |
| Members\@odata.count | Collection | AMT_PublicKeyCertificate.Enumerate().BootCount |
| Name | Collection | Static: "Boot Certificates Collection" |
| Description | Collection | Static: "Collection of Boot Certificates for this System" |

**Redfish Specification**: [CertificateCollection Schema](https://redfish.dmtf.org/schemas/v1/CertificateCollection.json)

### POST /redfish/v1/Systems/{device-guid}/Boot/Certificates/{CertificateId}/Actions/Certificate.Rekey - Rekey Boot Certificate Action

- **Description**: Regenerates keys for boot certificates used in secure boot
- **WS-Man Operations**:
  - `AMT_PublicKeyCertificate.Put()` - Update certificate key material
  - `AMT_PublicKeyManagementService.GenerateKeyPair()` - Generate new key pair
  - `CIM_UEFISecureBoot.RequestStateChange()` - Update secure boot database

| Property Name | Category | CIM Object |
|:--------------|:---------|:-----------|
| KeyType | Security | AMT_PublicKeyCertificate.KeyAlgorithm |
| KeyLength | Security | AMT_PublicKeyCertificate.KeyLength |
| ChallengePassword | Security | AMT_PublicKeyCertificate.ChallengePassword |

**Redfish Specification**: [Certificate Rekey Action](https://redfish.dmtf.org/schemas/v1/Certificate.json#/components/schemas/Certificate_Rekey)

### GET /redfish/v1/Systems/{device-guid}/SecureBoot/SecureBootDatabases - Secure Boot Databases Collection Endpoint

- **Description**: Retrieves the collection of secure boot databases for certificate and signature management
- **WS-Man Operations**:
  - `CIM_UEFISecureBoot.Get()` - Secure boot database information
  - `CIM_CertificateAuthority.Enumerate()` - Certificate authority database
  - `AMT_PublicKeyManagementService.Get()` - Public key management database

| Property Name | Category | CIM Object |
|:--------------|:---------|:-----------|
| Members\.\@odata.id | Collection | CIM_UEFISecureBoot.DatabaseID |
| Members\@odata.count | Collection | CIM_UEFISecureBoot.Databases.Count |
| Name | Collection | Static: "Secure Boot Databases Collection" |
| Description | Collection | Static: "Collection of Secure Boot Databases for this System" |

**Redfish Specification**: [SecureBootDatabaseCollection Schema](https://redfish.dmtf.org/schemas/v1/SecureBootDatabaseCollection.json)

### POST /redfish/v1/Systems/{device-guid}/SecureBoot/Actions/SecureBoot.ResetKeys - Reset Secure Boot Keys Action

- **Description**: Resets secure boot keys to factory defaults or platform-specific values
- **WS-Man Operations**:
  - `CIM_UEFISecureBoot.RequestStateChange()` - Reset secure boot configuration
  - `AMT_PublicKeyManagementService.ResetToDefaults()` - Reset key management to defaults
  - `CIM_CertificateAuthority.ResetKeys()` - Reset certificate authority keys

| Property Name | Category | CIM Object |
|:--------------|:---------|:-----------|
| ResetKeysType | Security | CIM_UEFISecureBoot.ResetType |
| ResetAllKeys | Security | CIM_UEFISecureBoot.ResetAllKeys |

**Redfish Specification**: [SecureBoot ResetKeys Action](https://redfish.dmtf.org/schemas/v1/SecureBoot.json#/components/schemas/SecureBoot_ResetKeys)

### GET /redfish/v1/Systems/{device-guid}/Memory/{MemoryId}/Assembly - Memory Assembly Information Endpoint

- **Description**: Retrieves assembly information for memory modules including physical location and components
- **WS-Man Operations**:
  - `CIM_PhysicalMemory.Get()` - Memory physical information
  - `CIM_PhysicalPackage.Pull()` - Memory package assembly data
  - `CIM_Slot.Pull()` - Memory slot and connector information

| Property Name | Category | CIM Object |
|:--------------|:---------|:-----------|
| Id | Assembly | Static: "Assembly" |
| Name | Assembly | Static: "Memory Assembly" |
| Description | Assembly | Static: "Assembly information for this Memory" |
| Assemblies | Assembly | CIM_PhysicalMemory assembly information |

**Redfish Specification**: [Assembly Schema](https://redfish.dmtf.org/schemas/v1/Assembly.json)

### GET /redfish/v1/Systems/{device-guid}/Memory/{MemoryId}/EnvironmentMetrics - Memory Environment Metrics Endpoint

- **Description**: Retrieves environmental metrics for memory modules including temperature and power consumption
- **WS-Man Operations**:
  - `CIM_NumericSensor.Get()` - Memory temperature sensors
  - `CIM_PhysicalMemory.Get()` - Memory power consumption data
  - `AMT_EnvironmentDetectionSettingData.Get()` - Environment monitoring settings

| Property Name | Category | CIM Object |
|:--------------|:---------|:-----------|
| Id | Metrics | Static: "EnvironmentMetrics" |
| Name | Metrics | Static: "Memory Environment Metrics" |
| TemperatureCelsius | Metrics | CIM_NumericSensor.CurrentReading (Temperature) |
| PowerWatts | Metrics | CIM_PhysicalMemory.PowerConsumption |

**Redfish Specification**: [EnvironmentMetrics Schema](https://redfish.dmtf.org/schemas/v1/EnvironmentMetrics.json)

### GET /redfish/v1/Systems/{device-guid}/Processors/{ProcessorId}/Assembly - Processor Assembly Information Endpoint

- **Description**: Retrieves assembly information for processors including socket and package details
- **WS-Man Operations**:
  - `CIM_Processor.Get()` - Processor physical information
  - `CIM_PhysicalPackage.Pull()` - Processor package assembly data
  - `CIM_Slot.Pull()` - Processor socket and connector information

| Property Name | Category | CIM Object |
|:--------------|:---------|:-----------|
| Id | Assembly | Static: "Assembly" |
| Name | Assembly | Static: "Processor Assembly" |
| Description | Assembly | Static: "Assembly information for this Processor" |
| Assemblies | Assembly | CIM_Processor assembly information |

**Redfish Specification**: [Assembly Schema](https://redfish.dmtf.org/schemas/v1/Assembly.json)

### GET /redfish/v1/Systems/{device-guid}/Processors/{ProcessorId}/EnvironmentMetrics - Processor Environment Metrics Endpoint

- **Description**: Retrieves environmental metrics for processors including temperature and power consumption
- **WS-Man Operations**:
  - `CIM_NumericSensor.Get()` - Processor temperature sensors
  - `CIM_Processor.Get()` - Processor power consumption data
  - `AMT_EnvironmentDetectionSettingData.Get()` - Processor environment monitoring

| Property Name | Category | CIM Object |
|:--------------|:---------|:-----------|
| Id | Metrics | Static: "EnvironmentMetrics" |
| Name | Metrics | Static: "Processor Environment Metrics" |
| TemperatureCelsius | Metrics | CIM_NumericSensor.CurrentReading (CPU Temperature) |
| PowerWatts | Metrics | CIM_Processor.PowerConsumption |

**Redfish Specification**: [EnvironmentMetrics Schema](https://redfish.dmtf.org/schemas/v1/EnvironmentMetrics.json)

### GET /redfish/v1/Systems/{device-guid}/PCIeDevices/{PCIeDeviceId}/Assembly - PCIe Device Assembly Information Endpoint

- **Description**: Retrieves assembly information for PCIe devices including slot location and mounting details
- **WS-Man Operations**:
  - `CIM_PCIDevice.Get()` - PCIe device physical information
  - `CIM_PhysicalConnector.Pull()` - PCIe slot connector information
  - `CIM_Slot.Pull()` - PCIe device slot details

| Property Name | Category | CIM Object |
|:--------------|:---------|:-----------|
| Id | Assembly | Static: "Assembly" |
| Name | Assembly | Static: "PCIe Device Assembly" |
| Description | Assembly | Static: "Assembly information for this PCIe Device" |
| Assemblies | Assembly | CIM_PCIDevice assembly information |

**Redfish Specification**: [Assembly Schema](https://redfish.dmtf.org/schemas/v1/Assembly.json)

### GET /redfish/v1/Systems/{device-guid}/PCIeDevices/{PCIeDeviceId}/EnvironmentMetrics - PCIe Device Environment Metrics Endpoint

- **Description**: Retrieves environmental metrics for PCIe devices including temperature and power consumption
- **WS-Man Operations**:
  - `CIM_NumericSensor.Get()` - PCIe device temperature sensors
  - `CIM_PCIDevice.Get()` - PCIe device power consumption
  - `AMT_EnvironmentDetectionSettingData.Get()` - PCIe device environment monitoring

| Property Name | Category | CIM Object |
|:--------------|:---------|:-----------|
| Id | Metrics | Static: "EnvironmentMetrics" |
| Name | Metrics | Static: "PCIe Device Environment Metrics" |
| TemperatureCelsius | Metrics | CIM_NumericSensor.CurrentReading (Device Temperature) |
| PowerWatts | Metrics | CIM_PCIDevice.PowerConsumption |

**Redfish Specification**: [EnvironmentMetrics Schema](https://redfish.dmtf.org/schemas/v1/EnvironmentMetrics.json)

### GET /redfish/v1/Systems/{device-guid}/Certificates - Certificates Collection Endpoint

- **Description**: Retrieves the collection of certificates for device identity and attestation
- **WS-Man Operations**:
  - `AMT_PublicKeyCertificate.Enumerate()` - Public key certificate enumeration
  - `CIM_CertificateAuthority.Pull()` - Certificate authority information
  - `AMT_TLSCredentialContext.Pull()` - TLS credential context

| Property Name | Category | CIM Object |
|:--------------|:---------|:-----------|
| Members\.\@odata.id | Collection | AMT_PublicKeyCertificate.InstanceID |
| Members\@odata.count | Collection | AMT_PublicKeyCertificate.Enumerate().Count |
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
  "Members\@odata.count": 2,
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




## Property Support Summary

This section provides a consolidated view of ComputerSystem properties that have implementation limitations or are not applicable in the Intel AMT environment.

### Properties with AMT Limitations

The following properties have limited support due to Intel AMT capabilities or WS-Man CIM implementation constraints:

| Property | CIM Object | Reason for AMT Limitation |
|:---------|:-----------|:--------------------------|
| AssetTag | CIM_ComputerSystem.AssetTag | Asset tag information may not be consistently available through AMT |
| PartNumber | CIM_ComputerSystem.PartNumber | Part number details may be limited in AMT system information |
| MemorySummary.MemoryMirroring | N/A | Memory mirroring configuration not exposed through AMT CIM classes |
| Boot.UefiTargetBootSourceOverride | AMT_BootSettingData.UefiTargetBootSourceOverride | UEFI-specific boot targets may have limited AMT support |
| Boot.BootNext | CIM_BootConfigSetting.BootNext | Next boot target configuration may be restricted in AMT |
| HostWatchdogTimer.* | N/A | Watchdog timer details and configuration not fully exposed through AMT |
| IdlePowerSaver.* | N/A | Advanced power saving configurations not available through AMT CIM |
| IndicatorLED | N/A | LED control capabilities limited in AMT environment |
| LastResetCause | N/A | Detailed reset cause information not tracked by AMT |
| LastResetTime | N/A | Reset timestamp information not consistently available |
| LocationIndicatorActive | N/A | Location indicator control not supported through AMT |
| OperatingSystem.Type | N/A | Host OS information limited in out-of-band AMT access |
| OperatingSystem.Version | N/A | Detailed OS version information not available through AMT |
| PowerCycleDelaySeconds | N/A | Power cycle timing configuration not exposed through AMT |
| PowerMode | N/A | Advanced power mode settings not available through AMT CIM |
| PowerOffDelaySeconds | N/A | Power off delay configuration not supported in AMT |
| PowerOnDelaySeconds | N/A | Power on delay configuration not supported in AMT |
| PowerRestorePolicy | N/A | Power restore policy settings not exposed through AMT |
| SKU | CIM_ComputerSystem.ElementName | SKU information may be incomplete through AMT system data |
| SecureBoot.* | N/A | Secure boot configuration details not available through AMT |
| SerialConsole.* | N/A | Serial console configuration limited in AMT environment |
| SubModel | CIM_ComputerSystem.OtherIdentifyingInfo | Sub-model information may be incomplete through AMT |
| TrustedModules | N/A | TPM module details not fully exposed through basic AMT |

### Properties Not Applicable for AMT

The following properties are not applicable for the kind of devices managed by the DMT console in Intel AMT environments:

| Property | CIM Object | Reason for Non-Applicability |
|:---------|:-----------|:-----------------------------|
| BootProgress.LastBootTimeSeconds | N/A | Boot progress monitoring not available in out-of-band AMT |
| BootProgress.LastState | N/A | Real-time boot state tracking not supported through AMT |
| BootProgress.LastStateTime | N/A | Boot state timestamps not available through AMT |
| FabricAdapters | N/A | High-speed fabric adapters not relevant for AMT-managed systems |
| GraphicsControllers | N/A | Graphics controller enumeration not supported through AMT |
| HostingRoles | N/A | Hosting roles not relevant for individual AMT endpoints |
| ManufacturingMode | N/A | Manufacturing mode not applicable for deployed AMT systems |
| Measurements | N/A | TPM measurements not supported in basic AMT implementations |
| MemoryDomains | N/A | Memory domain topology not available through AMT CIM classes |
| PCIeDevices | N/A | PCIe device enumeration not supported through AMT |
| PCIeFunctions | N/A | PCIe function details not available through AMT |
| Redundancy | N/A | Redundancy configurations not applicable for individual systems |
| USBControllers | N/A | USB controller enumeration not supported through AMT |
| Links.Chassis | CIM_SystemPackaging.Antecedent | Chassis relationship not applicable for AMT system management |
| LowestSupportedVersion | CIM_SoftwareIdentity.MinimumVersion | Minimum version constraints not relevant for AMT firmware |
| UefiDevicePaths | CIM_SoftwareIdentity.DevicePath | UEFI device paths not exposed through AMT software identity |




