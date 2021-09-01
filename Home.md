# Introduction
This Wiki aims to dynamically document the full SkeletonKey Product description, Architecture (physical and software based) as well as the underlining business plan throughout its entire lifecycle. 
## Product Description
The SkeletonKey is a device that allows users to open their gate, garage or any other device that uses a infrared remote to function, via a smartphone app that makes use Bluetooth. The device consist of a arduino chip that is connected to a basic gate remote chip. The arduino makes use of a sliding range algorithm to manage security, along with the built in security that comes with the remote chip itself.

Users are meant to install the key in range of the gate receiver and in range of the users Bluetooth device that is using the app. On first Use of any smartphone, a paring sequence is required from Android or IOS. The SkeletonKey's MAC Address is retrieved from API witch makes the connection sequence un-necessary. After pairing, authorized users can make use of the key.

To access the SkeletonKey, users are required to create an account and register as key owner. Additional optional information can be entered to improve user experience, for example the physical address of the key can be integrated with google maps to direct user to the location of the key. The owner of the key can invite additional users via email or cellphone number and assign them with roles that has with access terms or direct access terms for a user; terms will include properties like single use (access for either days, weeks or months) regular use (full access with optional time restrictions) or the co-owner use (a selected person who will have the same rights as the owner, except for removing initial owner).

# Architecture
## Full Project Architecture
The full SkelletonKey project consists of 4 distinct projects or stages. Firstly is the SkelletonKey API then the SkelletonKey smartphone app, a console application used to upload newly produced keys, their MAC address and security codes into the database via the API, and lastly is the physical SkeletonKey itself that is installed near the infrared receiver. 

## API
The API(Application Interface) is the center of the projects and manages all keys, users and user access. The API is ran from a Linux server, project build in dotnetCore and consist a dotnetCore API template project with a SQL server database. Docker and docker-compose is used to run both the API and database witch will run in separate containers and mapped using port mapping in docker-compose.

## App

### Android
### iOS

## Physical Key
The Physical key consist of a Arduino Nano (Arduino Uno used for development) microcontroller, a bluetooth/Wifi board used to connect to the smartphone app and a deconstructed infrared remote soldered to a output pin on the arduino board. In essence the Key just push the button on the infrared remote when pushed on app, this means that if the key is set up correctly and has a owner or a user with access, the user can follow the instructions of the infrared receiver to set the remote to function on that receiver by just pushing the button on the smartphone app instead of the remote itself.

## Console Application
The console application will be used in the manufacturing stage of the key. When the physical construction of a new key is complete some admin is required. Each SkelletonKey requires their own Unique Bluetooth name, this step requires a specific sketch to be uploaded to the device hat will change the Bluetooth name to a specific name. After the SkeletonKey is awarded with a new name some steps is followed to obtain the MAC address and UUID of the SkeletonKey. The console application will allow users to upload the new SkeletonKey with its Bluetooth name, Mac Address and UUID to the database via a endpoint on the API. This endpoint returns a security code that will be printed onto the physical key and used by the owner to register as the key's owner via the smartphone app. Key owners has full access and admin rights of the key. The security code can also be used to reset the key and award a new owner in case that in necessary.
 




