# Unit testing solidity smart contracts with remix-tests
##### Step 1: Create a smart contract `simple_storage.sol`
```
pragma solidity ^0.4.7;
contract SimpleStorage {
  uint public storedData;

  function SimpleStorage() public {
    storedData = 100;
  }

  function set(uint x) public {
    storedData = x;
  }

  function get() public view returns (uint retVal) {
    return storedData;
  }

}
```
##### Step 2: Create another smart contract to write unit tests for `simple_storage.sol` and name it `simple_storage_test.sol`

```
pragma solidity ^0.4.24;
import "./simple_storage.sol";

contract StorageTest {
  SimpleStorage foo;

  function beforeAll() {
    foo = new SimpleStorage();
  }

  function initialValueShouldBe100() public constant returns (bool) {
    //return Assert.equal(foo.get(), 100, "initial value is not correct");
    return foo.get() == 100;
  }

  function initialValueShouldBe200() public constant returns (bool) {
    //return Assert.equal(foo.get(), 200, "initial value is not correct");
    return foo.get() == 200;
  }
}

contract Storage2Test {
  SimpleStorage foo;
  uint i = 0;

  function beforeEach() {
    foo = new SimpleStorage();
    if (i == 1) {
      foo.set(200);
    }
    i += 1;
  }

  function initialValueShouldBe100() public constant returns (bool) {
    //return Assert.equal(foo.get(), 100, "initial value is not correct");
    return foo.get() == 100;
  }

  function initialValueShouldBe200() public constant returns (bool) {
    //return Assert.equal(foo.get(), 200, "initial value is not correct");
    return foo.get() == 200;
  }

}
```
##### Step 3: Save and click Run tests button to run unit tests written on `simple_storage_test.sol`
![Unit testing screenshot](https://user-images.githubusercontent.com/13261372/42247043-9fd7d6c0-7f3c-11e8-93ca-0f5ed7fd2e5f.png)