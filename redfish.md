# Redfish Support

## Table of Contents

- [Introduction](#introduction)
- [Redfish usage from DMT](#redfish-usage-from-dmt)
- [Architecture and Design](#architecture-and-design)
- [Redfish Resource Mapping](#redfish-resource-mapping)

## Introduction

**[Redfish](https://www.dmtf.org/standards/redfish)** is a modern, REST-based API standard developed by the **Distributed Management Task Force (DMTF)** for managing servers, storage systems, networking equipment, and other computing infrastructure. It provides a secure, scalable approach to systems management that replaces older protocols like IPMI (Intelligent Platform Management Interface) and traditional proprietary management interfaces. Key Characteristics of Redfish

1. RESTful Architecture - Uses standard HTTP/HTTPS methods (GET, POST, PATCH, DELETE)
1. Standardized Data Models - Common schema for representing hardware components with consistent naming conventions across vendors and well-defined resource relationships.
1. Security-First Design - Built-in authentication and authorization mechanisms, HTTPS/TLS encryption for all communications, Role-based access control (RBAC) and Event-driven security notifications

### Redfish API Structure

Redfish organizes system resources in a hierarchical tree structure:

```text
/redfish/v1/                             # Service Root
├── Systems/                             # Computer Systems
│   ├── 1/                               # Specific System
│   │   ├── Processors/                  # CPU Information
│   │   ├── Memory/                      # Memory Modules
│   │   ├── Storage/                     # Storage Controllers
│   │   ├── NetworkInterfaces/           # Network Adapters
│   │   └── Actions/                     # Available Actions
├── Chassis/                             # Physical Chassis
├── Managers/                            # Management Controllers
├── AccountService/                      # User Account Management
├── SessionService/                      # Session Management
├── EventService/                        # Event Subscriptions
└── UpdateService/                       # Firmware Updates
```

### Redfish in the DMT Context

The **DMT** leverages Redfish to provide unified management capabilities for Intel Active Management Technology (AMT) enabled devices. This integration offers several advantages:

1. Standardized Device Management -  Common API interface for all managed devices and simplified client integration for third-party tools
1. Enterprise Integration - Integration with existing enterprise management tools, Support for bulk operations across multiple devices, Standardized reporting and monitoring capabilities
1. Future-Proof Architecture - Built on industry standards that continue to evolve, Support for emerging hardware features through schema extensions, Compatibility with next-generation management tools.

## Redfish usage from DMT

The DMT Console exposes **Redfish APIs as additional endpoints** alongside the existing DMT REST APIs, effectively acting as a **Redfish Aggregator** for all Intel Active Management Technology (AMT) enabled devices under its management. This architecture provides a standardized Redfish interface while maintaining backward compatibility with existing DMT workflows.

### Device Onboarding Prerequisite

> **Important**: Before a device can be accessed via Redfish APIs, it **must be onboarded** to the DMT Console using existing DMT procedures as described in the [DMT Enterprise Device Activation, Addition](https://device-management-toolkit.github.io/docs/2.28/GetStarted/Enterprise/activateDevice/).

Once onboarded through DMT, the device becomes available via both:

- **DMT REST APIs** - Immediate availability for existing workflows
- **Redfish APIs** - Standards-compliant access through `/redfish/v1/` endpoints

Both API sets operate on the same underlying device infrastructure, with DMT serving as an intelligent **Redfish Aggregator** that:

- **Translates** between AMT device capabilities and Redfish data models
- **Aggregates** multiple AMT devices into a unified Redfish service root
- **Normalizes** device responses to conform to DMTF Redfish schemas
- **Proxies** Redfish requests to appropriate AMT devices
- **Maintains** consistent authentication and authorization across both API sets

### Redfish Workflow Sequence

The following sequence diagram illustrates the generic workflow for any Redfish API request through the DMT Console aggregator:

```mermaid
sequenceDiagram
    autonumber
    participant Client as Redfish Client
    participant DMT as DMT Console
    participant AMT1 as AMT Device 1
    participant AMT2 as AMT Device 2

    Note over DMT,AMT2: Prerequisites: Device Onboarding (must be completed first)

    Note over Client,AMT2: Generic Redfish API Operations (after onboarding)

    Client->>DMT: Redfish API Request
    DMT->>DMT: Authenticate and authorize request
    DMT->>DMT: Parse Redfish resource path

    alt Device-specific resources (Systems, Chassis, Managers)
        DMT->>DMT: Identify target devices
        DMT->>AMT1: Retrieve device data (WS-MAN Requests)
        DMT->>AMT2: Retrieve device data (WS-MAN Requests)
        AMT1-->>DMT: Device-specific response (WS-MAN Responses)
        AMT2-->>DMT: Device-specific response (WS-MAN Responses)
        DMT->>DMT: Transform device data to DMTF Redfish schema
        DMT->>DMT: Aggregate device collection
    else Service-level resources (SessionService, AccountService, EventService)
        DMT->>DMT: Process service-level operation
        DMT->>DMT: Generate service response from DMT configuration
        Note over DMT: No device interaction required
    end

    DMT->>DMT: Apply Redfish resource formatting
    DMT-->>Client: DMTF-compliant Redfish response
```

#### Device Mapping Example

When a device is onboarded to DMT, it becomes accessible via both API paradigms:

**DMT REST API Access:**

```bash
# Get device information via DMT API
GET /api/v1/devices/{device-uuid}
Authorization: Bearer {jwt-token}
```

**Redfish API Access:**

```bash
# Get same device via Redfish API
GET /redfish/v1/Systems/{device-uuid}
Authorization: Bearer {jwt-token} [TBD on how to support Authorization header]
```

Both endpoints provide access to the same AMT device, but with different data representations:

- **DMT API** returns DMT-specific JSON structure
- **Redfish API** returns DMTF-compliant ComputerSystem schema

#### Redfish Aggregation Workflow Example

The following sequence diagram illustrates how the DMT Console aggregates multiple onboarded AMT devices into a unified Redfish Systems collection:

```mermaid
sequenceDiagram
    autonumber
    participant Client as Redfish Client
    participant DMT as DMT Console
    participant AMT1 as AMT Device 1
    participant AMT2 as AMT Device 2

    Note over DMT,AMT2: Prerequisites: Device Onboarding (must be completed first)

    Note over Client,AMT2: Redfish API Operations (after onboarding)

    Client->>DMT: GET /redfish/v1/Systems/
    DMT->>DMT: Query onboarded devices
    DMT->>AMT1: Get system information (WS-MAN APIs)
    DMT->>AMT2: Get system information (WS-MAN APIs)
    AMT1-->>DMT: AMT-specific response (WS-MAN APIs)
    AMT2-->>DMT: AMT-specific response (WS-MAN APIs)

    DMT->>DMT: Transform to Redfish schema
    DMT->>DMT: Aggregate device collection
    DMT-->>Client: Redfish Systems Collection
```

### **Prerequisites Summary**

Before utilizing Redfish APIs for any AMT device:

✅ **Required Steps:**

1. Device must be **discoverable** on the network
2. Device must have **AMT enabled** and properly configured
3. Device must be **onboarded** through DMT's existing procedures
4. Device must be **healthy** and responsive in DMT console
5. User must have **valid authentication** to DMT console

This approach ensures that **all existing DMT investments and procedures remain valuable** while providing the additional benefit of standards-compliant Redfish access to the same managed infrastructure.

## Architecture and Design

DMT Console implementation follows the clean architecture principles to ensure modularity, scalability, and maintainability. The Redfish support is integrated into the DMT architectural layers (or circles) as follows:

### Controllers Layer

The Controllers layer will be extended to support Redfish API endpoints under the `/redfish/v1` namespace.

**Component**: Redfish Controller

- **Responsibility**: Processes incoming Redfish API requests
- **Functions**:
  - Request validation and parsing
  - Authentication and authorization enforcement for all the Redfish endpoints
  - Delegation to appropriate use case handlers
  - Response formatting according to DMTF Redfish specifications

Detailed authentication and authorization design specifications are documented in **[Redfish Authorization and Authentication support in DMT](redfish-authx)**.

### Use Cases Layer

TBD

### Entities Layer

TBD

### Redfish Resource Mapping

The following table provides a comprehensive overview of each Redfish resource type implemented within the DMT Console. Each resource type links to documentation covering implementation specifics and capabilities.

| **Resource Type** | **Category** | **Description** |
|---|---|---|
| **[Systems](redfish-systems)** | Device-Specific | Represents computer systems with ComputerSystem schema mapping from AMT data, including processor, memory, storage, network, power, thermal, and boot management capabilities |
| **[Chassis](redfish-chassis)** | Device-Specific | Provides physical hardware inventory including chassis information, thermal sensors, power supplies, fan control, physical security, asset tracking, and environmental monitoring |
| **[Managers](redfish-managers)** | Device-Specific | Manages AMT controller capabilities including network services, certificate management, logging, virtual media, remote console access, and firmware update mechanisms |
| **[AccountService](redfish-accountservice)** | Service-Level | Handles user account management within DMT context, including RBAC implementation, password policies, security settings, and account lifecycle management |
| **[SessionService](redfish-sessionservice)** | Service-Level | Manages authentication sessions, JWT token handling, session timeouts, cleanup procedures, and concurrent session limitations |
| **[EventService](redfish-eventservice)** | Service-Level | Provides event handling capabilities including subscription management, filtering, routing, push notifications, and event history logging |
| **[UpdateService](redfish-updateservice)** | Service-Level | Coordinates firmware updates across devices with scheduling, orchestration, progress tracking, status reporting, and rollback mechanisms |
