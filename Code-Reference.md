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
   "yourcompanyname1234-productname-test"
);

CognitiveVR.Core.init(initParams, delegate(CognitiveVR.Error initError) {
    CognitiveVR.Plugins.Session.Transaction().begin();
});
```



##### Initialize the plugin (Advanced)

```csharp
CognitiveVR.InitParams initParams = CognitiveVR.InitParams.create(
        "yourcompanyname1234-productname-test",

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
A Session Transaction should begin from your main menu. It will help contextualize game events and could contain nested transactions (such as "level"). For an explanation about nested transactions, refer to the Transactions page [here](https://github.com/CognitiveVR/cvr-sdk-unity/wiki/Transactions)

##### Begin a session
```csharp
    CognitiveVR.Plugins.Session.Transaction().begin();
```

##### End a session
```csharp
    CognitiveVR.Plugins.Session.Transaction().end();
```

# User Info
This can be used to track a user across multiple devices. A user's unique Steam ID is a good value to use as the userID.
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

# Device Info
This is sent automatically during Core.Init().

# Transactions
For an explanation about transactions, refer to the Transactions page [here](https://github.com/CognitiveVR/cvr-sdk-unity/wiki/Transactions)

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
Collections can be used to update variables, such as in-game currency
```csharp
CognitiveVR.Instrumentation.updateCollection("gems", currentGemCount, -itemCost, true);
```

# Tuning Variables
Tuning variables allow you to adjust your experience based on a segment of your users. Tuning variables are defined in the cognitiveVR Dashboard

```csharp
if (CognitiveVR.Tuning.getVar<bool>("premium", false))
{
    Debug.Log(CognitiveVR.Tuning.getVar<float>("welcomeTime", 3.0f));
}
```


