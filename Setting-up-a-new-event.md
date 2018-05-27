## Initialize new instance

- Create a new folder for your conference and use `Boa.py` to initialize configuration

```bash
mkdir myconference
cd myconference
Boa.py init files
```

- Edit `myconference/preferences/config.py` as required. Most importantly: set up the database configuration!
- To create the database tables run

```bash
Boa.py init database
```

- Further configuration files are located in `Boa/preferences`. All settings can overwritten creating the appropriate files in `myconference/preferences`. Similar email and HTML templates can be copied and customized.

- To start server in development/testing mode run

```bash
Boa.py test
```

- Furthermore you might want to [customimze](Customization) the templates used for email confirmation and invoice generation.