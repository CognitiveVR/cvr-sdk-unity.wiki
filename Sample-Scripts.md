Overview
==========
The assets in _Assets/CognitiveVR/_Sample_ are provided for easy implementation into your project. These can safely be removed or altered without affecting the functionality of the cognitiveVR SDK.

Because these scripts are intended for easy implementation, these try to make few assumptions about your project. You should review these scripts and simplify/optimize in ways specific to your project's needs. This page gives you a high level overview about these scripts.

##Sample Initialization
The Sample Initialization script and prefab are ready to drop into your project to initialize your connection to the cognitiveVR analytics server. You must initialize your project before you can send Transactions.

UserInfo is a unique identifier to track the _player_. It is optional, but by providing a value, you can slice your data and see how a user's experience changes over their course of using your product. We recommend using a user's SteamID if available. You can register UserInfo at any time during the user's session.

DeviceInfo is automatically gathered.


##Gaze Object
The Gaze Object script can be added to any GameObject in the scene to determine if the player is looking at this GameObject. This can be useful for determining if the player is paying attention to a specific object (such as a tutorial sign). This can also be useful during A/B testing.

On the Gaze Object component, there is a field for a unique **Gaze Object Name** to identify this object on the cognitiveVR dashboard, a field for the **Maximum Angle** to allow some inaccuracy in the camera's direction and a toggle to **Check Line of Sight**. If **Maximum Distance** is > 0, it allows you to ignore the player's gaze if it they are beyond this distance.

_Note how no Transactions are sent if the player has not looked at the Gaze Object. Also note how the Gaze Object sends the duration the player has looked at this object infrequently. These are two ways of reducing the number of HTTPRequests. Although this is fast, sending Transactions every frame will have a clear performance impact_

The interval in which each Gaze Object duration is sent is available in _Edit>Preferences...>cognitiveVR_. The default value is 10 seconds.

##Controller Tracker
The Controller Tracker script assumes you are using the SteamVR plugin and requires a SteamVR_TrackedController component.

When this script is added to a Controller GameObject within the SteamVR [CameraRig], it will create a Transaction when common controller inputs occur, specifically **TriggerClicked**, **TriggerUnclicked**, **Gripped**, **Ungripped **and **PadClicked**.

Sending Transactions for these common events may not be very helpful, depending on what you are trying to get from your data. For example, it may be easier to send one Transaction at the end of a level to see how many bullets a player had fired. These Transactions could be more valuable if you are trying to determine if certain gestures are difficult for some players to perform.


##Teleport Tracker
This component can be added to your Camera's parent GameObject, such as the SteamVR [CameraRig] prefab. This automatically sends a Transaction when this GameObject moves through space, such as when a player teleports by moving this parent GameObject. This script assumes the teleportation is performed as a fast movement, instead of an immediate position change, but will work with either method.

By default, the Teleport Tracker will include the distance of the teleportation. This is available in _Edit>Preferences...>cognitiveVR_.