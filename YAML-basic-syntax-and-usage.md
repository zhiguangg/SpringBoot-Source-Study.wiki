## YAML (YAML ain't Markup Language): usage -- Syntax

### the basics: 
* k: v: key value pair, space is manditory
* indentation
* key and value are case sensitive
### value 
* number, string, boolean: k: v : 

    string default no need to use double or single quote
    "": will not interpret special character
    '': will consider as string
* object, map:

    k: v

    ```
      friends:
        lastName: Stell
        age: 20

      friends: {lastName: Stell,age: 20}
    ```
* array(List, Set):
  
  `- used for an element`
  
  ```
   pets:
     - cat
     - dog
     - pig

   pets: [cat,dog,pig]
  ```
### 