![Welcome](img/header-photo.png)

[![](http://img.youtube.com/vi/1tKwxaoTalU/0.jpg)](https://www.youtube.com/watch?v=1tKwxaoTalU)

### **Step 1**: Download and install

**Download** the Unity package directly here: [CognitiveVR.unitypackage](https://github.com/CognitiveVR/cvr-sdk-unity/raw/master/dist/CognitiveVR.unitypackage).

**Install** the plugin from the menu: `Assets > Import Package > Custom Package`

### **Step 2**: Initialize the plugin

Open your main game controller script. This could be literally called `GameController.cs` or `GameManager.cs`. Within this script you need to add two simple lines of code to get started.

First, add the CognitiveVR namespace at the top:

```c#
using CognitiveVR;
```

Next, add this within your *start* function.

```c#
CognitiveVR.InitParams initParams = CognitiveVR.InitParams.create(
   "my-product-id"
);

Core.init(initParams, delegate(Error initError) {});
```

Now we need to find your product ID.

### **Step 3**: Get your product ID

[Sign up](https://dashboard.cognitivevr.io/signup) for an account.

After logging in, create a product and go to the `test` branch. Highlight and copy the product ID displayed in the address bar.

![Product ID](wiki/img/product-id-url.png)

Now we can replace the `"my-product-id"` in your *start* function with the correct product id. In this example, we would use `"demoorg-demoproduct-test"`

### **Step 4**: Send data!

Navigate back to our dashboard, once again to the *test* branch of your product, and click on the *Integration* tab.

<<<<<<< HEAD
![Integrations Tab](img/integrationstab.png)
=======
![Product ID](wiki/img/integrationstab.png)
>>>>>>> 2992d07980472c671c5afb8f198ec38e89007821

Click on *Enable*.

Now switch back to your Unity project and run the scene in the Editor. If you switch back to our dashboard once again, you will see your data start streaming in to our cloud!

![Integrations Data](img/integrationdetail.png)
