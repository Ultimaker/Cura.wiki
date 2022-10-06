## Making a build with GitHub Action

![Screenshot 2022-08-22 at 15 23 04](https://user-images.githubusercontent.com/23387864/185933204-efe445ba-0009-4677-a3d1-c11f8700c7ef.png)

## Latest Everything 
If you want a build with all the latest branches on main then the default settings are what you want. 
The only change you need to make is ticking the "Create the Installer".

## Using Specific Branches

### Cura Conan Version (2) 
To build Cura for a specific ticket the channel can be set to the ticket identifier.
```bash
    cura/latest@ultimaker/cura_1234
```

### Conan args (3)
If you want to use the dependencies from a specific ticket you must specify them here.
```bash
    --require-override=uranium/latest@ultimaker/cura_1234
```

### Create the Installer (4)
You must check this if you want to get an executable from the Action. Otherwise, you will get a zipped folder of the executable contents instead.

## Example: Creating a build for a ticket.
This will generate a build for the ticket CURA-1234. This will use the CURA-1234 branch for both Cura &
Uranium
![Screenshot 2022-08-22 at 15 48 36](https://user-images.githubusercontent.com/23387864/185936963-3752ff7b-05ff-44db-9296-a5782201da77.png)

## Example: Creating a build for latest stable
![Screenshot 2022-10-06 at 09 57 44](https://user-images.githubusercontent.com/23387864/194250988-87b63235-ee50-4be8-965a-e46e7d705d96.png)

