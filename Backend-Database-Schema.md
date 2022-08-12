# Database Schema Relations

 **User** _hasOne_ **Garage**

 **Garage** _hasMany_ **BluePrint**

 **BluePrint** _hasMany_ **Category**

 **BluePrint** _hasOne_ **BuildList**

 **Category** _hasMany_ **Spec**

 **Category** _hasMany_ **Project**

 **Project** _hasMany_ **Step**

 **DB Schema**![db schema](https://the-blueprint.s3.us-west-1.amazonaws.com/application-media/theBluePrint.png)
