![UE Version](https://img.shields.io/badge/Unreal%20Engine-4.27--5.9-0e1128?logo=unrealengine&logoColor=white)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![License: Fab Standard License (Fab EULA)](https://img.shields.io/badge/license-Fab%20Standard%20License%20%28Fab%20EULA%29-blue)](https://www.fab.com/eula)
[![X (formerly Twitter) Follow](https://img.shields.io/twitter/follow/Naotsun_UE?style=social)](https://twitter.com/Naotsun_UE)

# PulldownBuilder 

![Plugin](https://user-images.githubusercontent.com/51815450/173223798-f60374a1-1d14-4ac2-93c1-bdbab9fe5278.PNG)

<!--ts-->
   * [Description](#Description)
   * [Requirement](#Requirement)
   * [Installation](#Installation)
   * [Usage](#Usage)
      * [When using C++](#when-using-c)
      * [When don't using C++](#when-dont-using-c)
      * [PulldownListGenerator](#PulldownListGenerator)
      * [RowNameUpdater](#RowNameUpdater)
      * [Nodes](#Nodes)
   * [Settings](#Settings)
   * [Note](#Note)
   * [License](#License)
   * [Author](#Author)
   * [History](#History)
<!--te-->

## Description  

This plugin allows you to easily create a pull-down structure using a dedicated asset.  
For example, you can specify the Row Name of the data table in a pull-down menu like an enum instead of a string.  

![PulldownDetails](https://user-images.githubusercontent.com/51815450/173223818-c8297c9c-6a0d-4e4a-938d-a15f55df9c49.PNG)

## Requirement  

Supported Unreal Engine versions: 4.27 and 5.0–5.9.<br>
Target platform :  Windows, Mac, Linux (Runtime module has no platform restrictions)   

## Installation  

Put the Plugins/PulldownBuilder folder in your project's Plugins folder.  
Or install from the [marketplace](https://www.unrealengine.com/marketplace/en-US/product/pulldown-builder).  
If the feature is not available after installing the plugin, it is possible that the plugin has not been enabled, so please check if the plugin is enabled from Edit > Plugins.  

## Usage  

### ・When using C++   

[/Source/PulldownBuilderTest/PulldownBuilderTest.Build.cs](https://github.com/Naotsun19B/PulldownBuilder/blob/3b829357b2c9f013357a3ee30fcdb2b5a913aaf1/Source/PulldownBuilderTest/PulldownBuilderTest.Build.cs#L13)
```
using UnrealBuildTool;

public class PulldownBuilderTest : ModuleRules
{
	public PulldownBuilderTest(ReadOnlyTargetRules Target) : base(Target)
	{
		PCHUsage = PCHUsageMode.UseExplicitOrSharedPCHs;
	
		PublicDependencyModuleNames.AddRange(new string[] { "Core", "CoreUObject", "Engine", "InputCore" });

		PrivateDependencyModuleNames.AddRange(new string[] { "PulldownStruct" });
	}
}
```
First, we will use the structure included in the runtime module([`PulldownStruct`](https://github.com/Naotsun19B/PulldownBuilder/tree/master/Plugins/PulldownBuilder/Source/PulldownStruct)), so add it to the dependent module in [Project].Build.cs.  

[/Source/PulldownBuilderTest/TestPulldown.h](https://github.com/Naotsun19B/PulldownBuilder/blob/master/Source/PulldownBuilderTest/TestPulldown.h)
```
#pragma once

#include "CoreMinimal.h"
#include "PulldownStructBase.h"
#include "TestPulldown.generated.h"

USTRUCT(BlueprintType)
struct FTestPulldown : public FPulldownStructBase
{
	GENERATED_BODY()
	SETUP_PULLDOWN_STRUCT()

public:
	UPROPERTY(BlueprintReadOnly, EditAnywhere)
	int32 TestInt;

	UPROPERTY(BlueprintReadOnly, EditAnywhere)
	FString TestString;
};

USTRUCT(BlueprintType)
struct FTestPulldown2 : public FPulldownStructBase
{
	GENERATED_BODY()
	SETUP_PULLDOWN_STRUCT()
};
```
Next, define a structure that inherits from [`FPulldownStructBase`](https://github.com/Naotsun19B/PulldownBuilder/blob/master/Plugins/PulldownBuilder/Source/PulldownStruct/Public/PulldownStruct/PulldownStructBase.h) included in the runtime module([`PulldownStruct`](https://github.com/Naotsun19B/PulldownBuilder/tree/master/Plugins/PulldownBuilder/Source/PulldownStruct)).
You can define variables in addition to the string selected in the pull-down menu.  
The structure defined here is the structure for which the pull-down menu is displayed.  
By using `SETUP_PULLDOWN_STRUCT` added in version 2.4, you can now see which asset uses which pulldown structure and which value in the reference viewer.  
Please note that by resaving assets created with the previous version, the contents of the reference viewer will be updated.  

![CreatePulldownContents](https://user-images.githubusercontent.com/51815450/173223842-a5356544-b7ee-4979-9864-36986ee358ec.PNG)

Then build, launch the editor, and create a PulldownContents asset in the Content Browser.  

![PulldownStructType](https://user-images.githubusercontent.com/51815450/173223858-12fca014-5fb8-44b1-bbce-1d07c363edde.PNG)

Open the created asset and set `Pulldown Struct Type` to the structure defined earlier.    
You can't set the same structure for multiple PulldownContents assets.  

![PulldownListGenerator](https://user-images.githubusercontent.com/51815450/173223874-23a8d64b-545d-4fb4-8b89-b163a93df5fc.PNG)

Next, set the class that builds the list from which the pull-down menu is based.    
See the `Pulldown List Generator` section below for the classes that build lists.    

![Preview](https://user-images.githubusercontent.com/51815450/173223882-b88eba54-db31-4282-8b57-aa49f4ac4c1b.PNG)

With the settings up to this point, you can see the pull-down menu built by this PulldownContents asset in `Preview`.  
After that, if you use a structure defined by variables or function arguments, the pull-down menu will be displayed automatically.  

![PulldownPin](https://user-images.githubusercontent.com/51815450/173223894-288dc7c3-ca0b-47dc-b0c9-97e7999f6460.PNG)
![PulldownDetails](https://user-images.githubusercontent.com/51815450/173223818-c8297c9c-6a0d-4e4a-938d-a15f55df9c49.PNG)

### ・When don't using C++  

![CreatePulldownContents](https://user-images.githubusercontent.com/51815450/173223842-a5356544-b7ee-4979-9864-36986ee358ec.PNG)

First, create a PulldownContents asset in the Content Browser.  

![PulldownListGenerator](https://user-images.githubusercontent.com/51815450/173223874-23a8d64b-545d-4fb4-8b89-b163a93df5fc.PNG)

Next, set the class that builds the list from which the pull-down menu is based.  
See the `PulldownListGenerator` section below for the classes that build lists.   

![Preview](https://user-images.githubusercontent.com/51815450/173223882-b88eba54-db31-4282-8b57-aa49f4ac4c1b.PNG)

With the settings up to this point, you can see the pull-down menu built by this PulldownContents asset in `Preview`.  
After that, if you use `NativeLessPulldownStruct` for variables and function arguments, the pull-down menu will be displayed automatically.  
Unlike the one defined in C++, you can switch the PulldownContents asset from which the pull-down menu is based.  

![NativeLessPin](https://user-images.githubusercontent.com/51815450/173223970-d3d8e7e5-3f1c-4d9f-9293-71cdc35ebbe7.PNG)
![NativeLessDetails](https://user-images.githubusercontent.com/51815450/173223982-c93bd1dc-8470-4aca-906c-61617450cc00.PNG)

### ・PulldownListGenerator  

There is `PulldownListGenerator` as a class that builds the list that is the basis of the pull-down menu.
The following three `PulldownListGenerator`s are provided as standard.

|                 **Class**                  | **Function**                                                                                           | **Node**                                                                                                                                                                                                                                                                                                                                                                                         |
|:------------------------------------------:|--------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|       DataTablePulldownListGenerator       | List the Row Names of the data table assets set in `SourceDataTable` in the pull-down menu.            | If there is a variable named "PulldownTooltip" of any type FString, FName, or FText in a structure used as a row in a data table, the tooltip displays the string. </br> If there is a variable named "PulldownTextColor" of any type FColor, FLinearColor, or FSlateColor in a structure used as a row in a data table, the above text will be displayed in the pull-down menu with that color. |
|      StringTablePulldownListGenerator      | List the Keys of the string table assets set in `SourceStringTable` in the pull-down menu.             |                                                                                                                                                                                                                                                                                                                                                                                                  |
|     InputMappingsPulldownListGenerator     | List the elements of the input mapping set in the input of the project settings in the pull-down menu. |                                                                                                                                                                                                                                                                                                                                                                                                  |
|       ActorNamePulldownListGenerator       | The pull-down menu lists actors that are located in the currently open world and meet the criteria.    | `SelectedValue` is constructed in the form "WorldIdentifierName::ActorIdentifierName". The ActorIdentifierName part defaults to use the result of GetName, but you can create a class that inherits from `ActorIdentifierNameRegistry` to replace the way ActorIdentifierName is retrieved in any actor class.                                                                                   |
|        SimplePulldownListGenerator         | Set `PulldownRow` directly to enumerate its values in the pull-down menu.                              |                                                                                                                                                                                                                                                                                                                                                                                                  |
| (Deprecated)NameArrayPulldownListGenerator | List the elements of the array in the pull-down menu under `SourceNameArray`.                          |                                                                                                                                                                                                                                                                                                                                                                                                  |

To create your own `PulldownListGenerator`, inherit the [`UPulldownListGeneratorBase`](https://github.com/Naotsun19B/PulldownBuilder/blob/master/Plugins/PulldownBuilder/Source/PulldownBuilder/Public/PulldownBuilder/ListGenerators/PulldownListGeneratorBase.h) in C++ or BP and override the `GetPulldownRows`.  
The return value array will be listed in the pull-down menu.  
Since the object with the variable being edited and the variable being edited are passed as arguments, the contents of the list generated based on it can be changed.  

![BP_TestPulldown4PulldownListGenerator-GetPulldownRowsFromBlueprint](https://user-images.githubusercontent.com/51815450/177553308-a277f778-67d1-41aa-8495-2cba434ed423.png)

https://user-images.githubusercontent.com/51815450/177554749-425e7a4a-a17b-4202-be00-2c5b24244a73.mp4

If you have already implemented the same function as `ActorNamePulldownListGenerator` and when switching, there are differences in the format of `SelectedValue` and the way in which the world name is retrieved, you can override the processing with a class that inherits `UActorNamePulldownProcessOverride`.

| **Function Name**                                               | **Description**                                                                        |
|:----------------------------------------------------------------|----------------------------------------------------------------------------------------|
| GetWorldToActorBelong                                           | Returns the world to which it belongs based on the specified actor.                    |
| GetWorldIdentifierName                                          | Returns the unique name of the world to which it belongs based on the specified world. |
| SplitSelectedValueToWorldIdentifierNameAndActorIdentifierName   | Splits a built `SelectedValue` into a `WorldIdentifierName` and `ActorIdentifierName`. |
| BuildSelectedValueFromWorldIdentifierNameAndActorIdentifierName | Builds a `SelectedValue` from the `WorldIdentifierName and `ActorIdentifierName`.      |

### ・RowNameUpdater  

If the underlying data of the pull-down menu is updated (for example, the Row Name of the data table has changed), there is a mechanism to replace the already used value with the new name.  
The following assets are supported as standard.

| **Asset type** | **Updater class**                                                                                                                                                                            |
|:--------------:|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|   Blueprint    | [`UBlueprintUpdater`](https://github.com/Naotsun19B/PulldownBuilder/blob/master/Plugins/PulldownBuilder/Source/PulldownBuilder/Private/PulldownBuilder/RowNameUpdaters/BlueprintUpdater.h)   |
|   DataTable    | [`UDataTableUpdater`](https://github.com/Naotsun19B/PulldownBuilder/blob/master/Plugins/PulldownBuilder/Source/PulldownBuilder/Private/PulldownBuilder/RowNameUpdaters/DataTableUpdater.h)   |
|   DataAsset    | [`UDataAssetUpdater`](https://github.com/Naotsun19B/PulldownBuilder/blob/master/Plugins/PulldownBuilder/Source/PulldownBuilder/Private/PulldownBuilder/RowNameUpdaters/DataAssetUpdater.h)   |

In order to support assets other than these, it is necessary to inherit [`URowNameUpdaterBase`](https://github.com/Naotsun19B/PulldownBuilder/blob/master/Plugins/PulldownBuilder/Source/PulldownBuilder/Public/PulldownBuilder/RowNameUpdaters/RowNameUpdaterBase.h) in C ++ and implement the update process.

### ・Nodes

![CompareNodes](https://user-images.githubusercontent.com/51815450/223067854-f48de6a1-9766-4bdb-ad28-6944a9c86913.PNG)

Nodes is available that compares pull-down structures of the same type.  
If the comparison target is `NativeLessPulldownStruct`, you can set whether to also compare `Pulldown Source` of `NativeLessPulldownStruct` when comparing with `Strict Comparison` property from node details panel.  

![SwitchNodes](https://user-images.githubusercontent.com/51815450/223068042-7e42c339-aa07-4c57-bda1-9f8fe0d4665a.PNG)

Switch nodes is available that consists of the items that appear in the pull-down menu of the pull-down structure.  
If the target pulldown structure is `NativeLessPulldownStruct`, the property `Pulldown Contents` from the node details panel allows you to select the asset that the node's pin items are based on.    
Also, if the target pulldown structure is `Native Less Pulldown Struct` and a value that is not one of the items is passed, it will be output to the default pin.  

![FindActorByPulldownStructNode](https://github.com/user-attachments/assets/e7261b0b-93a2-4ad3-b162-832fd256e97a)

A node is available to retrieve actors from the values of pull-down structures constructed by `ActorNamePulldownListGenerator`.

A `Make Literal` node is available that constructs a literal value of a pull-down structure.  
Like the built-in `Make Literal Int` and similar nodes, the pull-down menu is displayed directly on the node, so you can select the value without opening the details panel.  
When the target is `NativeLessPulldownStruct`, you can select both `Pulldown Source` and `Selected Value` directly on the node.  

## Settings  

![EditorPreferences](https://user-images.githubusercontent.com/51815450/173224011-f82601a7-77e8-45fb-b74a-31ca17464163.PNG)

The items that can be set from the editor preferences are as follows.

| **Section** | **Item**                                   | **Description**                                                                                                 |
|-------------|--------------------------------------------|-----------------------------------------------------------------------------------------------------------------|
| Appearance  | Panel Size                                 | Specifies the panel size of the pull-down menu.                                                                 |
|             | Is Select when Double Click                | If this flag is true, you will need to double-click to select an item in the pull-down menu.                    |
|             | Should Inline Display When Single Property | If this flag is true, automatically inline a single property pull-down structure.                               |
|             | Notification Severity                      | Specifies the severity to focus the message log of notifications issued by this plugin.                         |
| Redirect    | Should Update When Source Row Name Changed | Specifies whether to perform automatic update processing of the pull-down menu using RowNameUpdater.            |
|             | Active Row Name Updater                    | Specifies the RowNameUpdater class to enable. Only the RowNameUpdater set here will perform the update process. |

![PulldownViewOptions](https://github.com/user-attachments/assets/88768430-f3af-467d-88f6-5ba6ebb91fdc)

The following items can be set using the combo button in the top right corner of the pull-down menu.

| **Item**              | **Description**                                                                                   |
|-----------------------|---------------------------------------------------------------------------------------------------|
| Disable Display Text  | Displays the selected value even if it is displayed in the item in the pull-down menu.            |
| Disable Text Coloring | Disables text coloring in the pull-down menu and display text for all items in the default color. |

## Note  

・The PulldownContents asset is an editor-only asset and will not be cooked into the package.  
・In UE4.27 and earlier, the reset to default value function cannot be implemented when inline displaying, so `Should Inline Display When Single Property` will be disabled.

## License

Source code is available on GitHub under the [MIT License](https://en.wikipedia.org/wiki/MIT_License).  
The package distributed on Fab is provided under the [Fab Standard License (Fab EULA)](https://www.fab.com/eula).  
Unless explicitly stated otherwise, all documentation content in this repository is © 2021-2026 Naotsun. All rights reserved.  

## Author  

[Naotsun](https://twitter.com/Naotsun_UE)

## History  

- (2026/12/13) v3.0<br>
  Added support for UE5.9 and fixed a Linux linker error involving `UAssetDefinition_PulldownContents`.

- (2026/06/21) v2.9  
  Added support for UE5.8  
  Added `Make Literal` node that constructs a literal value of a pull-down structure  
  Fixed multiple bugs in existing K2 nodes (Switch node, etc.)  
  Fixed crashes that occurred when exiting the editor  
  Fixed an issue where assets saved in previous versions could not be loaded due to a Linker Fatal  
  Fixed an issue where the `Identical` comparison of `StructContainer` was inverted  
  Verified that the plugin builds with Strict Includes / Non-Unity on all UE4.27-5.8 versions  

- (2025/11/17) v2.8  
  Added support for UE5.7  
  Fixed BP functions being called while loading assets  
  Fixed a bug where actors were not displayed in the pulldown list with ActorNamePulldownListGenerator  
  Fixed a bug where FindActorByPulldownStruct could not retrieve the target actor when the actor to be searched was placed in sublevels  
  Fixed the details panel update being called multiple times when starting and closing the editor  
  Changed comparison of pulldown structs to IgnoreCase  
  Changed the display text used in the editor to be taken from the pull-down struct  

- (2025/06/04) v2.7  
  Added support for UE5.6  
  Fixed an issue where the set value of a pull-down structure was unintentionally changed to the default value    
  Fixed an issue where `NativeLessPulldownStruct` could no longer be edited    
  Added a feature that allows you to set whether the pulldown structure configured in the PulldownContents asset supports switch node  
  Added a feature that allows you to set whether pulldown structures set in the PulldownContents asset to allow values that are not present in the list constructed from `PulldownListGenerator`  
  Added `PulldownListGenerator` which generates a pulldown list from actors placed in the world  
  Added `Find Actor By Pulldown Struct` node that retrieves actors from pulldown structures constructed by `ActorNamePulldownListGenerator`  
  Added a feature that allows you to color text displayed in the pull-down menu  
  Added a meta specifier that allows you to specify the color of the text displayed in the pull-down menu with `DataTablePulldownListGenerator`  
  Deprecated `NameArrayPulldownListGenerator` and added `SimplePulldownListGenerator` instead  
  Added view options to the pull-down menu  
  Fixed a bug where editor preference was not saved correctly  
  Changed to update the details panel when updating a PulldownContents asset  
  Changed so that the keyboard focus goes to the search box when the pull-down menu is opened  

- (2025/04/26) v2.6  
  Support before UE4.26 has been discontinued  
  Added a feature that allows you to set default values for pull-down structures in `PulldownListGenerator`  
  Changed to apply the default value set by the user when reset to default value is performed on the details panel or graph pin  

- (2024/12/26) v2.5  
  Added support for UE5.5  
  Fixed a bug that caused a crash in the sequence editor when `SETUP_PULLDOWN_STRUCT` was used  

- (2024/04/24) v2.4  
  Added support for UE5.4  
  Added a node that converts the pulldown structure to a string with the value set in `Selected Value`  
  Fixed a bug that caused an error on K 2 Node during packaging  
  Changed the pulldown content asset to be loaded asynchronously when the editor starts  
  It is now possible to specify the vertical and horizontal sizes of the pull-down menu individually in the pull-down content asset  
  Fixed a bug that caused a crash when using a pulldown structure in the sequencer key property  
  Fixed a bug where the value could not be saved correctly if the default value of the pulldown structure pin contained special characters  
  Added a feature that allows you to check which asset uses which pulldown structure and which value in the reference viewer  

- (2023/09/07) v2.3  
  Added support for UE5.3  
  Added the ability to set the values used at runtime and the data displayed in the pull-down menu on the editor separately  
  Added `LexFromString` function for pulldown structure

- (2023/06/09) v2.2  
  Fixed a bug that the details customization of the pull-down structure was not registered  
  Fixed a bug that caused nodes placed in level blueprints to update unnecessarily when the editor was launched  
  Added redefinition countermeasures to version-separated macros  
  Added `LexToString` function for pulldown structure

- (2023/05/16) v2.1  
  Fixed a bug that crashes when exiting the editor    
  Added macro to indicate if pulldown structure is available  
  Added support for UE5.2  

- (2023/03/06) v2.0  
  Added compare nodes for `NativeLessPulldownStruct`  
  Added switch nodes for pull-down structure  

- (2023/02/01) v1.9  
  Fixed a bug that crashes when starting the editor  
  Fixed a bug where generic not equal node was converted to pull-down structure not equal node  
  Fixed a bug that the display was not updated when the default value of the graph pin was changed  
  Default values can now be copied or pasted from the graph pin context menu  
  You can now open the PulldownContents asset underlying the variable pull-down structure from the context menu of the graph pin or details panel  

- (2022/11/08) v1.8  
  Fixed a crash when searching for a node when the editor language is other than English  
  Fixed a bug that pin value becomes invalid data  
  Fixed a bug that the search field did not work properly  
  Added support for UE5.1  

- (2022/07/07) v1.7  
  Changed to pass the object with the variable being edited and the variable being edited to the argument of `GetPulldownRows` of `PulldownListGenerator`  

- (2022/06/12) v1.6   
  Added comparison blueprint node between pull-down structures  
  The settings related to appearance are saved for each individual, and the settings related to redirect processing are saved in the project share  
  Added `PulldownListGenerator` to generate a pull-down list from the input settings

- (2022/04/06) v1.5   
  Fixed errors when building with strict includes

- (2021/10/17) v1.4   
  Added support for UE5.0  

- (2021/07/29) v1.3   
  The pull-down menu widget has been significantly improved so that tooltips can be displayed for each item  

- (2021/06/02) v1.2   
  Added the ability to replace already used values with new names when the underlying data in the pull-down menu is updated  

- (2021/05/29) v1.1   
  Fixed an issue where specifying a data table created from UserDefinedStruct as a PulldownContents asset would not work properly  

- (2021/05/09) v1.0   
  Publish plugin
