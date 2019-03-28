## query
* 获取所有usb设备：
```
devices: query usb://
= [
make object! [
    port: hid://vid-pid1/serialnum1/interface0
    discription: ...
]
make object! [
    port: hid://vid-pid1/serialnum1/interface1
    discription: ...
]
make object! [
    port: usb://vid-pid1/serialnum2/interface0
    discription: ...
]
make object! [
    port: usb://vid-pid1/serialnum2/interface1
    discription: ...
]
make object! [
    port: hid://vid-pid2/serialnum3/interface0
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

## open
```
port: open hid://vid-pid1/serialnum
= make port! [
    spec: make object! [
        scheme: 'hid
        user-info: none
        host: "vid-pid1"
        port: none
        path: %/
        target: %serialnum
        query: none
        fragment: none
        ref: hid://vid-pid1/serialnum
    ]
    scheme: make object! [
        
    ]
    actor: none
    awake: none
    state: make object! [
        state: 'init
        sub: none
        error: none
        closed?: false
        info: none
    ]
    data: none
]
```
