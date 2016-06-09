![Code Reference](img/codereference-header.png)

- [Initialization](#initialization)
- [Sessions](#sessions)
- [Users](#users)
- [Devices](#devices)
- [Transactions](#transactions)
- [Collections](#collections)
- [Tuning Variables](#tuning-variables)

# Initialization

##### Use the namespace (optional)

```csharp
using CognitiveVR;
```

##### Initialize the plugin (Simple)

```csharp
CognitiveVR.InitParams initParams = CognitiveVR.InitParams.create(
   "enter-your-product-id-here"
);

CognitiveVR.Core.init(initParams, delegate(CognitiveVR.Error initError) {
    CognitiveVR.Plugins.Session.Transaction().begin();
});
```



##### Initialize the plugin (Advanced)

```csharp
CognitiveVR.InitParams initParams = CognitiveVR.InitParams.create(
        "enter-your-product-id-here"

        CognitiveVR.EntityInfo.createUserInfo("John Smith"),
        
        CognitiveVR.EntityInfo.createDeviceInfo().setProperty(" SomeDeviceProperty", true)
        );
        
CognitiveVR.Core.init(initParams, delegate(CognitiveVR.Error initError) {
    if(CognitiveVR.Error.Success == initError)
        Debug.Log("onCognitiveVRInitComplete: " + initError.ToString());
    else
        Debug.LogError("onCognitiveVRInitComplete: " + initError.ToString());    
});
```

# Sessions
##### Begin a session
```csharp
    CognitiveVR.Plugins.Session.Transaction().begin();
```

##### End a session
```csharp
    CognitiveVR.Plugins.Session.Transaction().end();
```

# Users
```csharp
CognitiveVR.EntityInfo myNewUser = CognitiveVR.EntityInfo.createUserInfo(
    "John Smith",
    properties: new Dictionary<string, object> {
        { "PremiumUser", true },
        { "SignUpPromotionUsed", "FreeMonthTrial" }
    }
);

CognitiveVR.Core.registerUser(myNewUser, delegate(CognitiveVR.Error registerError) {});
```

# Devices

# Transactions

##### Instant Transaction
```csharp
CognitiveVR.Instrumentation.Transaction("An Event Happened").beginAndEnd();
```

##### Begin Extended Transaction
```csharp
CognitiveVR.Instrumentation.Transaction("An Event Started").begin();
```

##### End Extended Transaction
```csharp
CognitiveVR.Instrumentation.Transaction("An Event Ended").end();
```

# Collections

# Tuning Variables



