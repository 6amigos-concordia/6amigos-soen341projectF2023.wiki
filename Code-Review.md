# November 26, 2023

## `addBroker` Folder

### Coding Standard
The folder should be renamed to `AddBroker` to follow the project's naming convention.


![image](https://github.com/6amigos-concordia/6amigos-soen341projectF2023/assets/91811941/cf8fd73e-f343-49cb-8276-d8840d85d405)

### Readability and Maintainability
There should be an error component that handles error rather than console.log(). This will improve the project's maintainability.

![image](https://github.com/6amigos-concordia/6amigos-soen341projectF2023/assets/91811941/0bca7619-3e1f-48ee-85fb-a9f2ea7c252b)


There are multiple useState() in this component. We can reduce this to 1 useState that handles a Broker object.

![image](https://github.com/6amigos-concordia/6amigos-soen341projectF2023/assets/91811941/cfcb90f4-0438-412e-bf08-7c3470c5cbea)

A lot of repetitive code here:

![image](https://github.com/6amigos-concordia/6amigos-soen341projectF2023/assets/91811941/dfe0585f-5dd8-4880-9658-4e34d628e005)

This could be improved by using object restructuring, this will reduce the code clutter.

The api call should be in `api.js` file. This will allow us to reuse the api call function for other components if needed, also other developers be able to reuse the api call function for their components as well. Also, this will improve the readability of the component by reducing the amount of code.

### Error Handling

There are error handling within this component which ensures graceful handling in case of error.

### Testing

There is a unit test for this component and it is getting run for every Pull Request. This ensures the application is still working after changes.

![image](https://github.com/6amigos-concordia/6amigos-soen341projectF2023/assets/91811941/345a1fd4-e0cb-4b7b-a486-09e55e93a856)
