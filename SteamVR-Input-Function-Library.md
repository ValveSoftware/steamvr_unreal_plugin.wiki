## SteamVR Input Device Function Library Class Reference

- static **FSteamVRInputDevice** \* **GetSteamVRInputDevice** ()
- static void **GetFingerCurlsAndSplays** (EHand Hand, **FSteamVRFingerCurls** &amp;FingerCurls, **FSteamVRFingerSplays** &amp;FingerSplays, ESkeletalSummaryDataType SummaryDataType=ESkeletalSummaryDataType::VR\_SummaryType\_FromAnimation)
- static void **PlaySteamVR\_HapticFeedback** (ESteamVRHand Hand, float StartSecondsFromNow, float DurationSeconds=1.f, float Frequency=1.f, float Amplitude=0.5f)
- static void **GetCurlsAndSplaysState** (bool &amp;LeftHandState, bool &amp;RightHandState)
- static void **GetSkeletalState** (bool &amp;LeftHandState, bool &amp;RightHandState)
- static void **GetControllerFidelity** (EControllerFidelity &amp;LeftControllerFidelity, EControllerFidelity &amp;RightControllerFidelity)
- static void **SetCurlsAndSplaysState** (bool NewLeftHandState, bool NewRightHandState)
- static void **GetPoseSource** (bool &amp;bUsingSkeletonPose)
- static void **SetPoseSource** (bool bUseSkeletonPose)
- static void **GetSkeletalTransform** ( **FSteamVRSkeletonTransform** &amp;LeftHand, **FSteamVRSkeletonTransform** &amp;RightHand, bool bWithController=false)
- static void **GetLeftHandPoseData** (FVector &amp;Position, FRotator &amp;Orientation, FVector &amp;AngularVelocity, FVector &amp;Velocity)
- static void **GetRightHandPoseData** (FVector &amp;Position, FRotator &amp;Orientation, FVector &amp;AngularVelocity, FVector &amp;Velocity)
- static void **GetSteamVR\_ActionArray** (TArray\&lt; **FSteamVRAction** \&gt; &amp;SteamVRActions)
- static void **FindSteamVR\_Action** (FName ActionName, bool &amp;bResult, **FSteamVRAction** &amp;FoundAction, **FSteamVRActionSet** &amp;FoundActionSet, FName ActionSet=FName(&quot;main&quot;))
- static void **GetSteamVR\_ActionSetArray** (TArray\&lt; **FSteamVRActionSet** \&gt; &amp;SteamVRActionSets)
- static bool **GetSteamVR\_OriginTrackedDeviceInfo** ( **FSteamVRAction** SteamVRAction, **FSteamVRInputOriginInfo** &amp;InputOriginInfo)
- static void **FindSteamVR\_OriginTrackedDeviceInfo** (FName ActionName, bool &amp;bResult, **FSteamVRInputOriginInfo** &amp;InputOriginInfo, FName ActionSet=FName(&quot;main&quot;))
- static void **GetSteamVR\_OriginLocalizedName** ( **FSteamVRAction** SteamVRAction, TArray\&lt; ESteamVRInputStringBits \&gt; LocalizedParts, FString &amp;OriginLocalizedName)
- static void **ShowSteamVR\_ActionOrigin** ( **FSteamVRAction** SteamVRAction, **FSteamVRActionSet** SteamVRActionSet)
- static bool **FindSteamVR\_ActionOrigin** (FName ActionName, FName ActionSet=FName(&quot;main&quot;))
- static bool **GetSteamVR\_HandPoseRelativeToNow** (FVector &amp;Position, FRotator &amp;Orientation, ESteamVRHand Hand=ESteamVRHand::VR\_Left, float PredictedSecondsFromNow=0.f)
- static float **GetSteamVR\_GlobalPredictedSecondsFromNow** ()
- static float **SetSteamVR\_GlobalPredictedSecondsFromNow** (float NewValue)
- static void **ShowAllSteamVR\_ActionOrigins** ()
- static bool **ResetSeatedPosition** ()
- static FTransform **GetUETransform** (VRBoneTransform\_t SteamBoneTransform)
- static void **RegenActionManifest** ()
- static void **RegenControllerBindings** ()
- static void **ReloadActionManifest** ()
- static void **LaunchBindingsURL** ()

### Detailed Description

Definition at line 312 of file SteamVRInputDeviceFunctionLibrary.h.

### Member Function Documentation

#### void USteamVRInputDeviceFunctionLibrary::FindSteamVR\_Action (FName  _ActionName_, bool &amp;  _bResult_, FSteamVRAction &amp;  _FoundAction_, FSteamVRActionSet &amp;  _FoundActionSet_, FName  _ActionSet_ = FName(&quot;main&quot;))[static]

Search for a valid action matching the given action name and action set

##### Parameters:

| _ActionName_ | - The name of the action to look for (e.g. TeleportLeft) |
| --- | --- |
| _ActionSet_ | - The name of the action set that the action belongs to (e.g. main). Default is &quot;main&quot; |

##### Returns:

bresult - The result of the search

FoundAction - The action if found

FoundActionSet - The action set if found

Definition at line 352 of file SteamVRInputDeviceFunctionLibrary.cpp.

#### bool USteamVRInputDeviceFunctionLibrary::FindSteamVR\_ActionOrigin (FName  _ActionName_, FName  _ActionSet_ = FName(&quot;main&quot;))[static]

Search and show the current binding of a provided action name and action set in the user&#39;s HMD

##### Parameters:

| _SteamVRAction_ | - The action that we will lookup the current binding for |
| --- | --- |
| _SteamVRActionSet_ | - The action set that the action belongs to. Defaults to &quot;main&quot; |

Definition at line 510 of file SteamVRInputDeviceFunctionLibrary.cpp.

#### void USteamVRInputDeviceFunctionLibrary::FindSteamVR\_OriginTrackedDeviceInfo (FName  _ActionName_, bool &amp;  _bResult_, FSteamVRInputOriginInfo &amp;  _InputOriginInfo_, FName  _ActionSet_ = FName(&quot;main&quot;))[static]

Find and return information about the tracked device associated from the input source.

##### Parameters:

| _SteamVRAction_ | - The action that&#39;s the source of the input |
| --- | --- |

##### Returns:

InputOriginInfo - The origin info of the action

bool - whether the operation is successful or not

Definition at line 430 of file SteamVRInputDeviceFunctionLibrary.cpp.

#### void USteamVRInputDeviceFunctionLibrary::GetControllerFidelity (EControllerFidelity &amp;  _LeftControllerFidelity_, EControllerFidelity &amp;  _RightControllerFidelity_)[static]

Retrieve skeletal tracking level for all controllers

##### Returns:

LeftControllerFidelity - The skeletal tracking level of the left controller

RightControllerFidelity - The skeletal tracking level of the right controller

Definition at line 133 of file SteamVRInputDeviceFunctionLibrary.cpp.

#### void USteamVRInputDeviceFunctionLibrary::GetCurlsAndSplaysState (bool &amp;  _LeftHandState_, bool &amp;  _RightHandState_)[static]

Check Whether or not Curls and Splay values are being retrieved per frame from the SteamVR Input System

##### Returns:

LeftHandState - Whether or not curls and splay values are being retrieved from the left hand

RightHandState - Whether or not curls and splay values are being retrieved from the right hand

Definition at line 113 of file SteamVRInputDeviceFunctionLibrary.cpp.

#### void USteamVRInputDeviceFunctionLibrary::GetFingerCurlsAndSplays (EHand  _Hand_, FSteamVRFingerCurls &amp;  _FingerCurls_, FSteamVRFingerSplays &amp;  _FingerSplays_, ESkeletalSummaryDataType  _SummaryDataType_ = ESkeletalSummaryDataType::VR\_SummaryType\_FromAnimation)[static]

Get the finger curl and splay for a give hand in the current frame

##### Parameters:

| _Hand_ | - Which hand to get the finger curls and splay values for |
| --- | --- |
| _FingerCurls_ | - Curl values for each finger pair this frame |

Definition at line 661 of file SteamVRInputDeviceFunctionLibrary.cpp.

#### void USteamVRInputDeviceFunctionLibrary::GetLeftHandPoseData (FVector &amp;  _Position_, FRotator &amp;  _Orientation_, FVector &amp;  _AngularVelocity_, FVector &amp;  _Velocity_)[static]

Retrieve the left hand pose information - position, orientation and velocities

##### Returns:

Position - Translation from the pose data matrix in UE coordinates

Orientation - Orientation derived from the pose data matrix in UE coordinates

AngularVelocity - The angular velocity of the hand this frame

Velocity - The velocity of the hand this frame

Definition at line 305 of file SteamVRInputDeviceFunctionLibrary.cpp.

#### void USteamVRInputDeviceFunctionLibrary::GetPoseSource (bool &amp;  _bUsingSkeletonPose_)[static]

Check whether we are using a skeleton pose or the raw controller pose for the orientation and position of the motion controller

##### Parameters:

| _bUseSkeletonPose_ | - Whether or not we are using the skeleton pose instead of the controller raw pose |
| --- | --- |

Definition at line 189 of file SteamVRInputDeviceFunctionLibrary.cpp.

#### void USteamVRInputDeviceFunctionLibrary::GetRightHandPoseData (FVector &amp;  _Position_, FRotator &amp;  _Orientation_, FVector &amp;  _AngularVelocity_, FVector &amp;  _Velocity_)[static]

Retrieve the right hand pose information - position, orientation and velocities

##### Returns:

Position - Translation from the pose data matrix in UE coordinates

Orientation - Orientation derived from the pose data matrix in UE coordinates

AngularVelocity - The angular velocity of the hand this frame

Velocity - The velocity of the hand this frame

Definition at line 314 of file SteamVRInputDeviceFunctionLibrary.cpp.

#### void USteamVRInputDeviceFunctionLibrary::GetSkeletalState (bool &amp;  _LeftHandState_, bool &amp;  _RightHandState_)[static]

Check Whether or not controllers attached to either hand have Skeletal Input support

##### Returns:

LeftHandState - Whether or not the controller attached to the player&#39;s left hand have skeletal input support

RightHandState - Whether or not the controller attached to the player&#39;s right hand have skeletal input support

Definition at line 123 of file SteamVRInputDeviceFunctionLibrary.cpp.

#### void USteamVRInputDeviceFunctionLibrary::GetSkeletalTransform (FSteamVRSkeletonTransform &amp;  _LeftHand_, FSteamVRSkeletonTransform &amp;  _RightHand_, bool  _bWithController_ = false)[static]

Retrieve the live skeletal input bone values from SteamVR

##### Returns:

LeftHand - Per bone transform values for the left hand skeleton

RightHand - Per bone transform values for the right hand skeleton

##### Parameters:

| _bWithController_ | - Whether or not retrieve skeletal input values with controller |
| --- | --- |
| _bXAxisForward_ | - Whether or not the Skeleton has the X axis facing forward |

Definition at line 207 of file SteamVRInputDeviceFunctionLibrary.cpp.

#### void USteamVRInputDeviceFunctionLibrary::GetSteamVR\_ActionArray (TArray\&lt; FSteamVRAction \&gt; &amp;  _SteamVRActions_)[static]

Retrieve the input actions for this project

##### Returns:

SteamVRActions - Input actions defined in this project

Definition at line 323 of file SteamVRInputDeviceFunctionLibrary.cpp.

#### void USteamVRInputDeviceFunctionLibrary::GetSteamVR\_ActionSetArray (TArray\&lt; FSteamVRActionSet \&gt; &amp;  _SteamVRActionSets_)[static]

Retrieve the input action sets for this project

##### Returns:

SteamVRActionSets - Input action sets defined in this project

Definition at line 392 of file SteamVRInputDeviceFunctionLibrary.cpp.

#### float USteamVRInputDeviceFunctionLibrary::GetSteamVR\_GlobalPredictedSecondsFromNow ()[static]

Returns the the current value of the global PredictedSecondsFromNow use in any Get Pose Action Data calls (i.e. Getting controller transform) A value of -9999.f triggers a GetPoseActionDataForNextFrame, otherwise GetPoseActionRelativeToNow is called with this value

##### Returns:

float - The current Predicted Seconds From Now from the SteamVRInput device

Definition at line 580 of file SteamVRInputDeviceFunctionLibrary.cpp.

#### bool USteamVRInputDeviceFunctionLibrary::GetSteamVR\_HandPoseRelativeToNow (FVector &amp;  _Position_, FRotator &amp;  _Orientation_, ESteamVRHand  _Hand_ = ESteamVRHand::VR\_Left, float  _PredictedSecondsFromNow_ = 0.f)[static]

Returns the data for the hand transform at any point in time from current time, given a relative number of seconds

##### Parameters:

| _Hand_ | - The hand that we&#39;re going to retrieve the transform for |
| --- | --- |

##### Returns:

Position - The position of the hand at the point in time, given a relative number of seconds, from the current time

Orientation - The rotation of the hand at the point in time, given a relative number of seconds, from the current time

bool - Whether or not the call was succesful

Definition at line 528 of file SteamVRInputDeviceFunctionLibrary.cpp.

#### void USteamVRInputDeviceFunctionLibrary::GetSteamVR\_OriginLocalizedName (FSteamVRAction  _SteamVRAction_, TArray\&lt; ESteamVRInputStringBits \&gt;  _LocalizedParts_, FString &amp;  _OriginLocalizedName_)[static]

Retrieve the localized name of the origin of a given action (e.g. &quot;Left Hand Index Controller Trackpad&quot;)

##### Parameters:

| _SteamVRAction_ | - The action that we will lookup the last active origin for |
| --- | --- |
| _LocalizedParts_ | - Bitfields to specify which origin parts to return |

##### Returns:

OriginLocalizedName - The localized name of the origin of a given action (e.g. &quot;Left Hand Index Controller Trackpad&quot;)

Definition at line 444 of file SteamVRInputDeviceFunctionLibrary.cpp.

#### bool USteamVRInputDeviceFunctionLibrary::GetSteamVR\_OriginTrackedDeviceInfo (FSteamVRAction  _SteamVRAction_, FSteamVRInputOriginInfo &amp;  _InputOriginInfo_)[static]

Returns information about the tracked device associated from the input source.

##### Parameters:

| _SteamVRAction_ | - The action that&#39;s the source of the input |
| --- | --- |

##### Returns:

InputOriginInfo - The origin info of the action

bool - whether the operation is successful or not

Definition at line 402 of file SteamVRInputDeviceFunctionLibrary.cpp.

#### FSteamVRInputDevice \* USteamVRInputDeviceFunctionLibrary::GetSteamVRInputDevice ()[static]

Retrieve the first available SteamVR Input device currently active in a game

Definition at line 759 of file SteamVRInputDeviceFunctionLibrary.cpp.

#### FTransform USteamVRInputDeviceFunctionLibrary::GetUETransform (VRBoneTransform\_t  _SteamBoneTransform_)[static]

Get the SteamVR Bone Transform value in UE coordinates

##### Parameters:

| _SteamBoneTransform_ | - The SteamVR Bone Transform value to get the UE coordinates for |
| --- | --- |

Definition at line 633 of file SteamVRInputDeviceFunctionLibrary.cpp.

#### void USteamVRInputDeviceFunctionLibrary::LaunchBindingsURL ()[static]

Open the SteamVR Controller Input Dashboard in the user::s default browser

Definition at line 650 of file SteamVRInputDeviceFunctionLibrary.cpp.

#### void USteamVRInputDeviceFunctionLibrary::PlaySteamVR\_HapticFeedback (ESteamVRHand  _Hand_, float  _StartSecondsFromNow_, float  _DurationSeconds_ = 1.f, float  _Frequency_ = 1.f, float  _Amplitude_ = 0.5f)[static]

Generate haptic feedback in the requested controller

##### Parameters:

| _Hand_ | - Which hand to send the controller feedback to |
| --- | --- |
| _StartSecondsFromNow_ | - When to start the haptic feedback |
| _DurationSeconds_ | - How long to have the haptic feedback active |
| _Frequency_ | - Frequency used in the haptic feedback |
| _Amplitude_ | - Amplitude used in the haptic feedback |

Definition at line 40 of file SteamVRInputDeviceFunctionLibrary.cpp.

#### void USteamVRInputDeviceFunctionLibrary::RegenActionManifest ()[static]

Regenerate the action manifest used by SteamVR Input System

Definition at line 80 of file SteamVRInputDeviceFunctionLibrary.cpp.

#### void USteamVRInputDeviceFunctionLibrary::RegenControllerBindings ()[static]

Regenerate Controller Bindings for supported SteamVR Controller types

Definition at line 91 of file SteamVRInputDeviceFunctionLibrary.cpp.

#### void USteamVRInputDeviceFunctionLibrary::ReloadActionManifest ()[static]

Live reload the action manifest and register it to the SteamVR Input System

Definition at line 102 of file SteamVRInputDeviceFunctionLibrary.cpp.

#### bool USteamVRInputDeviceFunctionLibrary::ResetSeatedPosition ()[static]

Sets the zero pose for the seated tracker coordinate system to the current position and yaw of the HMD. After this call, calls that pass TrackingUniverseSeated as the origin will be relative to this new zero pose.

NOTE: This function overrides the user&#39;s previously saved seated zero pose and should only be called as the result of a user action. Users are also able to set their seated zero pose via the SteamVR Dashboard.

Definition at line 615 of file SteamVRInputDeviceFunctionLibrary.cpp.

#### void USteamVRInputDeviceFunctionLibrary::SetCurlsAndSplaysState (bool  _NewLeftHandState_, bool  _NewRightHandState_)[static]

Tell SteamVR Whether or not to retrieve Curls and Splay values per frame

##### Parameters:

| _NewLeftHandState_ | - Whether or not curls and splay values will be retrieved for the left hand |
| --- | --- |
| _NewRightHandState_ | - Whether or not curls and splay values will be retrieved for the right hand |

Definition at line 179 of file SteamVRInputDeviceFunctionLibrary.cpp.

#### void USteamVRInputDeviceFunctionLibrary::SetPoseSource (bool  _bUseSkeletonPose_)[static]

Set whether to use skeleton pose or the raw controller pose for the orientation and position of the motion controller

##### Parameters:

| _bUseSkeletonPose_ | - Whether or not to use the skeleton pose instead of the controller raw pose |
| --- | --- |

Definition at line 198 of file SteamVRInputDeviceFunctionLibrary.cpp.

#### float USteamVRInputDeviceFunctionLibrary::SetSteamVR\_GlobalPredictedSecondsFromNow (float  _NewValue_)[static]

Sets the the current value of the global PredictedSecondsFromNow to use in any Get Pose Action Data calls (i.e. Getting controller transform) A value of -9999.f will trigger a GetPoseActionDataForNextFrame, otherwise GetPoseActionRelativeToNow will be called with this value

##### Parameters:

| _NewValue_ | - The value for PredictedSecondsFromNow that will be used by the SteamVRInput device for Get Action Pose Data calls |
| --- | --- |

##### Returns:

float - The current Predicted Seconds From Now from the SteamVRInput device

Definition at line 594 of file SteamVRInputDeviceFunctionLibrary.cpp.

#### void USteamVRInputDeviceFunctionLibrary::ShowAllSteamVR\_ActionOrigins ()[static]

Shows all current bindings for the current controller in the user&#39;s headset

Definition at line 609 of file SteamVRInputDeviceFunctionLibrary.cpp.

#### void USteamVRInputDeviceFunctionLibrary::ShowSteamVR\_ActionOrigin (FSteamVRAction  _SteamVRAction_, FSteamVRActionSet  _SteamVRActionSet_)[static]

Show the current binding of a given action in the user&#39;s HMD

##### Parameters:

| _SteamVRAction_ | - The action that we will lookup the current binding for |
| --- | --- |
| _SteamVRActionSet_ | - The action set that the action belongs to |

Definition at line 491 of file SteamVRInputDeviceFunctionLibrary.cpp.