## Index
* [Greeter](#greeter)
* [Events](#event)
* [Payable](#payable)
* [OpenZeppelin MintableToken](#mintabletoken)
* [CryptoKitties](#cryptokitties)
### Greeter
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
![greeter execution interface](https://user-images.githubusercontent.com/13261372/42047255-6c5c4a42-7b1d-11e8-9fc3-7184191a2449.png)

***


### Event
```
pragma solidity ^0.4.19;

contract Eventc {

  event Top(string yolo);

  function event_testing() public {
    emit Top('Hello');
  }
}
```
![event](https://user-images.githubusercontent.com/13261372/42047882-34232dd8-7b1f-11e8-8d3b-d563fb270e52.png)
![event_notification](https://user-images.githubusercontent.com/13261372/42047884-34a47a1e-7b1f-11e8-8f77-fbe88ce5c341.png)
![event_details](https://user-images.githubusercontent.com/13261372/42048375-b4b01ab4-7b20-11e8-80e3-f8f802607f62.png)

***


### Payable
![payable](https://user-images.githubusercontent.com/13261372/37715551-4a5f38b0-2d42-11e8-8b31-c1ad13ac7972.png)
```
pragma solidity ^0.4.19;

contract Payable {
    mapping(address => uint256) public vault;
    event Deposit(
        address indexed _from,
        uint _value
    );

    function deposit() public payable {
        // Events are emitted using `emit`, followed by
        // the name of the event and the arguments
        // (if any) in parentheses. Any such invocation
        // (even deeply nested) can be detected from
        // the JavaScript API by filtering for `Deposit`.
        vault[msg.sender] = msg.value;
        emit Deposit(msg.sender, msg.value);
    }
}
```

### ERC20 Mintable Token
![screenshot from 2018-03-21 20-20-37](https://user-images.githubusercontent.com/13261372/37716847-7b187234-2d45-11e8-8cea-5af8ec38457d.png)
```
pragma solidity ^0.5.0;

import 'https://github.com/OpenZeppelin/zeppelin-solidity/contracts/token/ERC20/ERC20Mintable.sol';

contract GustavoCoin is ERC20Mintable {
    string public name = "GUSTAVO COIN";
    string public symbol = "GUS";
    uint8 public decimals = 18;
}

```

### CryptoKitties
![screenshot from 2018-03-21 22-26-50_result](https://user-images.githubusercontent.com/13261372/37724661-4c87dc5e-2d57-11e8-9c7f-b5ef828e2602.png)
![screenshot from 2018-03-21 22-26-50](https://user-images.githubusercontent.com/13261372/37724663-4cb865f4-2d57-11e8-9869-ea190e7e4c29.png)
