The Qt Property system is usable for all classes that inherit for QObject. 
The primary Qt for properties can be found at [Qt Properties](https://doc.qt.io/qt-6/properties.html)

The primary way that properties are implemented is via the use of the Q_PROPERTY macro in the header file for the class.

The generic form of the Macro is: 
> 
>  Q_PROPERTY(type  name ... options)  
>   
>  where:  
>+    **type** is the data type of the property.  
>+    **name** is the name of the property.
>+    **options** will be detailed at bit later. 


