## Making a build with GitHub Action

![Screenshot 2022-08-22 at 15 23 04](https://user-images.githubusercontent.com/23387864/185933204-efe445ba-0009-4677-a3d1-c11f8700c7ef.png)

## Latest Everything 
If you would like a build with all the latest branches on main then the default settings are what you want. 
The only change you need to make is ticking the "Create the Installer".

## Using Specific Branches

### Cura Conan Version (2) 
To build Cura for a specific ticket the channel can be set to the ticket identifier.
```bash
    cura/latest@ultimaker/cura_1234
```

### Conan args (3)
If you want to use the dependencies from a specific ticket you must specifiy them here.
```bash
    --require-override=uranium/latest@ultimaker/cura_1234
```

### Create the Installer (4)
You must check this if you want to get an executable from the Action. Otherwise you will get a zipped folder of the executable contents instead.

