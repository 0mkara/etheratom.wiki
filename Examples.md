## Index
* [Greeter](#Greeter)
* [Events](#Events)
### Greeter
![greeter execution interface](https://user-images.githubusercontent.com/13261372/37712113-e30b6746-2d38-11e8-80cc-c5ec2a946727.png)

```
/* Hello world contract */
pragma solidity ^0.4.18;
import '../mortal/mortal.sol';

contract Greeter is Mortal {
    /* Define variable greeting of the type string */
    string greeting;

    /* This runs when the contract is executed */
    function Greeter(string _greeting) public {
        greeting = _greeting;
    }

    /* Main function */
    function greet() public constant returns (string) {
        return greeting;
    }
}
```

### Event
![event](https://user-images.githubusercontent.com/13261372/37713329-98ac2ee8-2d3c-11e8-83e2-7542aeb54a49.png)
```
pragma solidity ^0.4.19;

contract Eventc {

  event Top(string yolo);

  function event_testing() public {
    emit Top('Hello');
  }
}
```