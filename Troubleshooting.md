# Game Crashes
If at any point during modding, you find that your game has crashed or are met with the Unreal Engine Error Reporter, a detailed error report will automatically be copied to your clipboard, even if it does not appear on screen. You can simply `Ctrl+V` or paste into a text editor to see the full error.

Bellow are some common crashes and solutions to them.

### FAsyncPackage::FindExistingImport class mismatch MaterialInstanceConstant != Material
This crash occurs when you assign a material instead of an expected material instance when creating your references in unreal engine editor. Make sure to double check **umodel** and the original **.uasset** to see what type of onject the game wants linked. Things prefixed with **MI_** are usually material instances, which are different from materials.

# Model Deformed Incorrectly
# Texture Appearing Incorrectly