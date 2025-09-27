# Usage Events Java Client

This is the Java client for the BillAgent Usage Events API.

## Installation

### Maven

```xml
<dependency>
    <groupId>com.billagent</groupId>
    <artifactId>usage-events</artifactId>
    <version>0.10.1-alpha</version>
</dependency>
```

### Gradle

```gradle
implementation 'com.billagent:usage-events:0.10.1-alpha'
```

## Usage

```java
import com.billagent.usageevents.*;
import com.billagent.usageevents.api.*;
import com.billagent.usageevents.model.*;

public class Example {
    public static void main(String[] args) {
        // Configure the API client
        ApiClient client = new ApiClient();
        client.setBasePath("https://api.billagent.ai");
        client.setApiKey("your-api-key-here");
        
        // Create the API instance
        UsageEventsApi api = new UsageEventsApi(client);
        
        // Process a usage event
        V1IntakeUsageEventRequest usageEvent = new V1IntakeUsageEventRequest();
        usageEvent.setSkuId("your-sku-id");
        usageEvent.setContractUuid("your-contract-uuid");
        usageEvent.setEventTime(Instant.now());
        
        try {
            V1IntakeUsageEventResponse response = api.intakeUsageEvent(usageEvent);
            System.out.println("Term matches: " + response.getTermMatches());
        } catch (ApiException e) {
            System.err.println("Error: " + e.getMessage());
        }
    }
}
```

## API Reference

### UsageEventsApi

#### `intakeUsageEvent(V1IntakeUsageEventRequest body)`

Processes a usage event and returns matched terms.

**Parameters:**
- `body`: The usage event data

**Returns:**
- `V1IntakeUsageEventResponse`: Response containing term matches and errors

## Authentication

This client uses API key authentication. Get your API key from the BillAgent dashboard.

## License

Copyright 2025 BillAgent.ai Inc.
