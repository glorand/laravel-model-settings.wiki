* Flatten (dot notation arrays)

* Using another method name other than settings()

You can use another name (other than settings), you can do by defining a $settingsName property. This will forward calls to the method (such as configurations()) to the settings() method.

* A white list of default settings to save in DB

You can define a list of settings (first level keys), on apply these values will be saved in DB.