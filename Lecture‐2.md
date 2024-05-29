### Android Debug Bridge (adb)
It is a versatile command-line tool that lets you communicate with a device.

The adb command facilitates a variety of device actions, such as installing and debugging apps. adb provides access to a Unix shell that you can use to run a variety of commands on a device.

It is a client-server program that includes three components:

• A client, which sends commands. The client runs on your development machine. You can invoke a client from a command-line terminal by issuing an adb command.

• A daemon (adbd), which runs commands on a device. The daemon runs as a background process on each device. The daemon on the Android device connects with the server on the host PC over USB or TCP, which connects to the client that is used by the end-user over TCP.

• A server, which manages communication between the client and the daemon. The server runs as a background process on your development machine. The default port number on which the adb server runs is 5037.

ADB is included in the Android SDK Platform Tools package, which is installed at ${ANDROID_HOME}/platform-tools/.

If the Android SDK is not installed in the system, we can use the sudo apt install android-tools-adb command to install adb as a system package.

After the PATH environment variable is set appropriately, we verify the program execution by typing adb in the terminal.

![image](https://github.com/ddeepika42/Android_security/assets/59677495/dd32d21e-e249-4413-9a95-56437b00e8f5)

> Android Virtual Device (AVD) is started by typing the following command.
![image](https://github.com/ddeepika42/Android_security/assets/59677495/0f7daa8d-6dc9-4c89-888b-805196b04626)

> Start the emulator:
![image](https://github.com/ddeepika42/Android_security/assets/59677495/6c6a84be-d4de-4005-91e2-cd029ca4124d)

### Basic ADB Commands
> Open new command prompt 
![image](https://github.com/ddeepika42/Android_security/assets/59677495/3dc45097-95a6-40fe-b41b-e66f69c2cff7)

![image](https://github.com/ddeepika42/Android_security/assets/59677495/dbfdecf0-e1fc-4c5c-9b9e-bf815e85e295)

- Once you are in the shell, you can execute many Linux-based commands to interact with the Android operating system

```id```
![image](https://github.com/ddeepika42/Android_security/assets/59677495/63468662-0cbf-4ef0-95a9-670897cacca6)

```ls```
![image](https://github.com/ddeepika42/Android_security/assets/59677495/6983cdc2-b4ac-45fa-a32c-e742d8f67d9c)

```sdcard```
![image](https://github.com/ddeepika42/Android_security/assets/59677495/c8fdf291-b099-4dad-b1c4-bc4e6c78997f)

```pm list packages```

- It is an utility program for retrieving various kinds of information related to the application packages that are currently installed on the device.

![image](https://github.com/ddeepika42/Android_security/assets/59677495/7c181e2b-fe42-4424-ad3c-11a9a61848fe)

```pm list packages | grep youtube```

- In order to view the packages of a specific application, enter the below command

![image](https://github.com/ddeepika42/Android_security/assets/59677495/bd3845d4-7ef5-4340-a020-dd636e5b96a8)

> pm list packages has various options to configure the output. -3 option is used to filter and display only show third party packages. -s option is used to filter and display only system packages.

![image](https://github.com/ddeepika42/Android_security/assets/59677495/d34ff8a4-16fe-49e2-a0be-6eba01bb90e8)
![image](https://github.com/ddeepika42/Android_security/assets/59677495/108fa9a3-155b-4ff2-9add-0ce5b9883ebd)

```ps -A | grep example```

-To check the Process ID (PID) of the currently running applications, we use the ps -A command.

![image](https://github.com/ddeepika42/Android_security/assets/59677495/f7af07c4-d9dd-4131-88a1-bad1de75f195)

```package```

![image](https://github.com/ddeepika42/Android_security/assets/59677495/f5961710-ab8f-41b3-ba0a-4e7ec949f82c)

- After entering the above command, we use adb ‘pull’ to grab a particular apk.

![image](https://github.com/ddeepika42/Android_security/assets/59677495/74180fa7-863b-4fe0-a434-74b0c393988e)

![image](https://github.com/ddeepika42/Android_security/assets/59677495/13647c9c-f0ad-46f0-a718-bca9fb034992)

```echo "This is some file" > somefile.txt```

- To copy some files from host system to the emulated device. I have created a somefile text file to transfer

![image](https://github.com/ddeepika42/Android_security/assets/59677495/b03f2e3c-8645-40a7-b9ca-b1ee9d3713e8)

```adb push somefile.txt /sdcard/```

- We use adb push 

![image](https://github.com/ddeepika42/Android_security/assets/59677495/d8d8476d-9b64-4dac-9ddd-7e231108cb29)
![image](https://github.com/ddeepika42/Android_security/assets/59677495/825a5f03-7661-41ea-be27-f0524a9c8e8a)

### Find Application UID

- Next to display all the running process in the emulated android device:

![image](https://github.com/ddeepika42/Android_security/assets/59677495/940920dd-4b56-4459-b6bb-0aa01af76c1a)

```Method 1```

![image](https://github.com/ddeepika42/Android_security/assets/59677495/45bedba5-4679-4211-8f63-6564e9f2d122)

```Method 2```

![image](https://github.com/ddeepika42/Android_security/assets/59677495/6a94369b-5c91-4837-8346-60644871f69c)








