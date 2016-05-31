### Initialization

Use the namespace (optional)

```c#
using CognitiveVR;
```

Initialize the plugin

```c#
CognitiveVR.InitParams initParams = CognitiveVR.InitParams.create(
   "enter-your-product-id-here"
);

CognitiveVR.Core.init(initParams, delegate(CognitiveVR.Error initError) {});
```

### Transactions

```csharp
CognitiveVR.Instrumentation.Transaction("An Event Happened").beginAndEnd();
```

```csharp
CognitiveVR.Instrumentation.Transaction("An Event Started").begin();
```

```csharp
CognitiveVR.Instrumentation.Transaction("An Event Ended").end();
```

### Tuning Variables

### Collections

