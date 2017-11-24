### Summary
* [Menu navigation](#menu-navigation)
* [Printing, selecting data](#printing-selecting-data)
    * [Filtering](#filtering)
    * [Restricting retrieved parameters](#restricting-retrieved-parameters)
    * [Handling menu options](#handling-menu-options)
* [Adding entries](#adding-entries)
* [Editing entries](#editing-entries)
    * [Updating properties](#updating-properties)
    * [Unsetting properties](#unsetting-properties)
    * [Enabling and disabling entries](#enabling-and-disabling-entries)
    * [Moving entries](#moving-entries)
* [Removing entries](#removing-entries)
* [Other operations executing](#other-operations-executing)

With the client returned after connecting, we are able to do a handfull of operations. Let's check them out.
# Menu Navigation
Once we have connected to the routerboard and a [`RosApiMenu`](https://github.com/aluisiora/routeros-client/blob/master/src/RosApiMenu.ts) client was returned, we then use it to navigate through the menus so we can do our operations.
To do that, we use the `menu()` function and giving it the menu we want to navigate to, it will return a [`RosApiOperations`](https://github.com/aluisiora/routeros-client/blob/master/src/RosApiOperations.ts) object so we are able to do some operations in that said menu.
Let's see an example:
#### menu(path: string): [RosApiOperations](https://github.com/aluisiora/routeros-client/blob/master/src/RosApiOperations.ts)
```javascript
routeros.connect().then((client) => {
    // Connected successfully

    const addressMenu = client.menu("/ip address");

    // We can either use the "/ip address" syntax or
    // the usual API syntax like "/ip/address"
    const accessMenu = client.menu("/ip/proxy/access");

    console.log(addressMenu); // is at /ip address
    console.log(accessMenu); // is at /ip proxy access

}).catch((err) => {
    // Error when trying to connect
    console.log(err);
});
```
Note: the `menu()` function will always return a new [`RosApiOperations`](https://github.com/aluisiora/routeros-client/blob/master/src/RosApiOperations.ts) object, so you don't need to worry about having to change back to a previous menu, you can reuse it anywhere you want once created.
# Printing, selecting data
Once we navigate to the menu we want, and having the `RosApiOperations` object, we can then start doing operations with it. Let's start by printing some data using the `get()` command:
#### get(data?: object): Promise<object[]>
```javascript
routeros.connect().then((client) => {
    // Connected successfully

    const addressMenu = client.menu("/ip address");

    // This would translate to something like
    // '/ip address print'
    addressMenu.get().then((addresses) => {

        // Addresses is an array of objects of 
        // all addresses from the '/ip address' menu
        console.log(addresses);

    }).catch((err) => {
        // Error getting data
        console.log(err);
    });

}).catch((err) => {
    // Error when trying to connect
    console.log(err);
});
```
There are other aliases you can use:
 * `get(data?: object)`
 * `getAll(data?: object)`
 * `print(data?: object)`
 
The array returned when getting the entries from a menu will be formated to be used in a way that we won't need to get the object properties by name, we can do it by index. Example:
```javascript
{
    address: "192.168.88.1/24",
    network: "192.168.88.0",
    interface: "ether5",
    actualInterface: "ether2-master"
}
```
Note that the `actualInterface` was formatted from routeros's `actual-interface`. All dashed properties are converted to camelCase, so you don't need to call it like `address['actual-interface']`, you can call it by index like `address.actualInterface`. Other considerations:
 * All properties that would start with a dot `.` gets the dot removed, which means that `.id`, `.nextid` and `.dead` are converted to `id`, `nextid` and `dead` respectively.
 * Values that are all numbers are parsed to float, allowing you to do calculations directly, otherwise it would be considered a string and concatenated in case you would make a sum.
 * `true` or `false` strings are parsed to boolean.

Note: if your workflow uses snake_case instead of camelCase, [use this tip]().
## Filtering
We can query when printing data using the `where()` function. Example:
```javascript
const addressMenu = client.menu("/ip address");

addressMenu.where("interface", "ether5").get().then((addresses) => {

    // Addresses will be all addresses from interface ether5
    console.log(addresses);

}).catch((err) => {
    // Error getting data
    console.log(err);
});
```
You can also pass an object when querying:
```javascript
addressMenu.where("interface", "ether5").get();
// Or
addressMenu.where({interface: "ether5"}).get();
```
Where function is chainable, so you can do either:
```javascript
addressMenu.where("interface", "ether5").where("network", "192.168.88.0").get();
// Or
addressMenu.where({interface: "ether5", network: "192.168.88.0"}).get();
```
You are able to get a bit more literal:
```javascript
addressMenu
    .where("interface", "ether5")
    .andWhere("network", "192.168.88.0")
    .get();
```
It is possible to use operations like `AND`, `OR`, `NOT` and etc. Examples:
```javascript
// OR
addressMenu
    .where("interface", "ether5")
    .orWhere("interface", "ether2")
    .get();

// NOT
addressMenu
    .whereNot("interface", "ether5")
    .get();

// AND + NOT
addressMenu
    .where("interface", "ether5")
    .andWhereNot("network", "192.168.88.0")
    .get();

// OR + NOT
addressMenu
    .where("interface", "ether5")
    .orWhereNot("interface" "ether2")
    .get();

// HIGHER THAN
const interfaceMenu = client.menu("/interface");
interfaceMenu
    .whereHigher("mtu", 1500)
    .get();

// LOWER THAN
interfaceMenu
    .whereLower("l2mtu", 1600)
    .get();

// Property exists and has a value
interfaceMenu
    .whereExists("comment") // or whereNotEmpty("comment")
    .get();

// Property doesn't exists or has no value
interfaceMenu
    .whereEmpty("comment") // or whereNotExists("comment")
    .get();
```
Note: when querying using objects, all parameters are compared with the `AND` operation.
### Filtering non-list menus
The RouterOS has menus that are not a list of entries, like "/system routerboard". In thoses cases, if you use the `get()` method, it would always return an array with length equal to 1. You can save time by using the `getOne()` function:
```javascript
const routerboardMenu = client.menu("/system routerboard");
routerboard.getOne().then((rbProps) => {

    console.log(rbProps);
    // rbProps {
    //     routerboard: "yes",
    //     model: "1100AHx2",
    //     serialNumber: "341102190E12",
    //     firmwareType: "p2020",
    //     factoryFirmware: 2.39,
    //     currentFirmware: 3.02,
    //     upgradeFirmware: 3.24
    // }

}).catch((err) => {
    // Error getting data
})
```
You can also use one of the aliases:
 * `find(data?: object)`
 * `getOne(data?: object)`
 * `getOnly(data?: object)`

## Restricting retrieved parameters
We can filter the parameters that we want to retrieve by using the `select()` function. Example:
#### select(fields: string | string[])
```javascript
addressMenu.select("id", "address", "interface").get().then((addresses) => {

    console.log(addresses);
    // addresses[0] {
    //     id: "*A1",
    //     address: "192.168.88.1",
    //     interface: "ether5"
    // }

}).catch((err) => {
    // Error getting data
});
```
This will omit all other properties, retrieving only the ones you asked for. Depending on the usage, opting to use `select()` can increase the performance of the query. You can also pass an array of properties:
```javascript
const props = ["id", "address", "interface"];
addressMenu.select(props).get();
```
You can also use the aliases:
 * `select(fields: string | string[])`
 * `only(fields: string | string[])`
 * `proplist(fields: string | string[])`
## Handling menu options
There are some menus on the routerOS that accepts some options when printing data. Imagine you want to print all the interfaces and you also want to pass the `detail` to get all properties of the menu, to do that we use the `options()` method. It follow the same principle of the `select()` function, example:
#### options(opts: string | string[], ...args: string[])
```javascript
interfaceMenu.options("detail").get();
// You can use multiple parameters
interfaceMenu.options("detail", "stats", "oid").get();
// Or pass them all as an array
interfaceMenu.options(["detail", "stats", "oid"]).get();
```
Note: careful when using the interval or follow and etc. option this way, when you are expecting continuous flow of data, use the [stream]() instead.

Keep in mind that the options is used only for parameters that don't accept values. If you do need to pass an options that needs a value, use the `query()` method instead. Example:
#### query(key: object | string, value?: string)
```javascript
interfaceMenu.query("file", "afiletosavetheprint.txt").get();
```
This is not very beautiful, but in this specific case you can use the `exec()` method like so:
```javascript
interfaceMenu.exec("print", {
    file: "afiletosavetheprint.txt"
}).then((data) => {
    // Command executed successfully
    console.log(data); // any data that your command should return, if any
}).catch((err) => {
    // Error executing the command
});
```
You can see more of the `exec()` method [here]().

Other aliases for `query()`:
 * `query(key: object | string, value?: string)`
 * `filter(key: object | string, value?: string)`