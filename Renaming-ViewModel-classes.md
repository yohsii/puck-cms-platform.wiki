If you rename a ViewModel class, it's content will need to be updated to reflect this change, otherwise visiting pages of the renamed class will error and you won't be able to edit that page in the back office until you update the `Type` property of the content and republish.

you can do this by visiting the the Settings->Orphaned Models page and mapping the old Type which no longer exists to a new Type from the available ViewModels.

**Take care to select the right ViewModel for the new Type! also, backup your database before making this change!**