# Database Schema Relations

 **User** _hasOne_ **Garage**

 **Garage** _hasMany_ **BluePrint**

 **BluePrint** _hasMany_ **Category**

 **BluePrint** _hasMany_ **Project**

 **BluePrint** _hasOne_ **BuildList**

 **Category** _hasMany_ **Spec**

![db schema](./application-media/theBluePrintSchema.pdf)