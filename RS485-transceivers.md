# RS485 transceivers

There are a lot of  modules/transceivers that can be used. Most of them use the [MAX485](https://datasheets.maximintegrated.com/en/ds/MAX1487-MAX491.pdf) IC.

Some examples of modules i've tried during the test are:

### Crappy chinese module
![china_crappy_module.png](http://www.ivanvaccari.it/arduino/rs485-communicator/china_crappy_module.png)

These modules can be found on ebay, Amazon and a lot of distributors for a bunch of cents but **PAY ATTENTION** because these modules uses cloned MAX485 IC and their behavior randomly unpredictable.

Let's also check the circuit design:

![china_crappy_module_design.png](http://www.ivanvaccari.it/arduino/rs485-communicator/china_crappy_module_design.png)

As you can see, Driver enable pin is tied to a pullup resistor, making it behave in write mode by default. This can be disruptive for the communicatio (especially when more devices are connected to the same bus). To make it work i had to **desolder** all the R1, R2, R3, R4 resistors from the module.


### RS485 IC
![max485.png](http://www.ivanvaccari.it/arduino/rs485-communicator/max485.png)

These ic's are the pure transceiver without additional modules. While they are for sure more compact than the prebuilt module, they are most of the times more expensive but if we get them from an affordable distributor we are sure that we will not have any functional problem.
I tried with [Maxim integrated IC MAX485](https://datasheets.maximintegrated.com/en/ds/MAX1487-MAX491.pdf) from [RS Components](https://www.rs-online.com) and i had literally zero problems making them work in my [Circuit sample](https://github.com/grisson2/rs485-communicator/wiki/Circuit-sample-&-cable).

Also, you can check for Texas instruments's [SN65LBC184](http://www.ti.com/lit/ds/symlink/sn65lbc184.pdf) or newest [THVD1419](http://www.ti.com/lit/ds/symlink/thvd1429.pdf) who are pin-to-pin compatible with the MAX485 but also have a transient voltage suppressor in order to protect the IC from high voltage interferences.

 