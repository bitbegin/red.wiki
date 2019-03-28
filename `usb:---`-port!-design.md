## query
* 获取所有usb设备：
```
devices: query usb://
= [
make object! [
    port: hid://vid-pid1/serialnum
    discription: ...
]
make object! [
    port: hid://vid-pid2/serialnum
    discription: ...
]
make object! [
    port: usb://vid-pid1/serialnum
    discription: ...
]
...
```
* 获取vid-pid1的所有usb设备：
```
devices: query usb://
= [
make object! [
    port: hid://vid-pid1/serialnum
    discription: ...
]
make object! [
    port: usb://vid-pid1/serialnum
    discription: ...
]
...
```
* 获取所有hid设备：
```
devices: query hid://
= [
make object! [
    port: hid://vid-pid1/serialnum
    discription: ...
]
make object! [
    port: hid://vid-pid2/serialnum
    discription: ...
]
...
```

* 获取vid-pid1的所有hid设备：
```
devices: query hid://
= [
make object! [
    port: hid://vid-pid1/serialnum
    discription: ...
]
...
```