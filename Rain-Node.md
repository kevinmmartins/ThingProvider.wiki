## Rain Node

  Get information about rain sensor

 ![alt text](https://user-images.githubusercontent.com/20428703/39284286-e34afcc8-48e8-11e8-9743-cfb94a5d2a45.JPG)
 ![alt text](https://user-images.githubusercontent.com/20428703/39284287-e3878b7a-48e8-11e8-987f-88dd75ce16ca.JPG)
 
Resources:
 ### GET
 http://192.168.0.10:98/rainDigitalValue
 ![alt text](https://user-images.githubusercontent.com/20428703/39284285-e30d17dc-48e8-11e8-8707-59f249e5c0c7.PNG)
 
 Json example:
 ```json
{
    "rainDigitalValue": 0,
    "id": "1",
    "name": "rainAPI",
    "hardware": "arduino",
    "connected": true
}
```
 ### GET
 http://192.168.0.10:98/rainAnalogicValue
 ![alt text](https://user-images.githubusercontent.com/20428703/39284284-e2ceb4f6-48e8-11e8-997c-3d55163f525c.PNG)

  Json example:
  ```json
 {
    "rainAnalogicValue": 131,
    "id": "1",
    "name": "rainAPI",
    "hardware": "arduino",
    "connected": true
}
```