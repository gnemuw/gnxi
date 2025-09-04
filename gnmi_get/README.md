# gNMI Get

A simple shell binary that performs a GET against a gNMI Target.

## Install

```
go get github.com/google/gnxi/gnmi_get
go install github.com/google/gnxi/gnmi_get
```

## Run

```
./gnmi_get \
  -xpath "/system/openflow/agent/config/datapath-id" \
  -xpath "/system/openflow/controllers/controller[name=main]/connections/connection[aux-id=0]/state/address" \
  -target_addr localhost:9339 \
  -target_name target.com \
  -key client.key \
  -cert client.crt \
  -ca ca.crt
```

### Notes

Optional flags:

- `-xpath_target` sets the gNMI `Path.Target` (logical datastore / device context). If omitted, the `Target` field is left empty.
- `-max_recv_msg_size` increases the gRPC client max receive size (bytes). Default `0` means use gRPC's built-in 4MiB limit. Set this higher when large Get responses (e.g. full routing tables) trigger `ResourceExhausted` errors. Example:

```
./gnmi_get -xpath_target CONFIG_DB -xpath /system/state -target_addr localhost:9339 -target_name target.com -max_recv_msg_size $((64<<20))
```
