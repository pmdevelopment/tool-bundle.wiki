## Post Install

Add the bundles script handler to your composer.json:

    {
        [...]
        "scripts": {
            "post-install-cmd": [
                [...]
                "PM\\Bundle\\ToolBundle\\Composer\\ScriptHandler::setup"
            ],
        },
        [...]
    }

### DoctrineMigrationsBundle 

* Executing `doctrine:migrations:migrate`