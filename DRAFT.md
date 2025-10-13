# FAQ

## how to run nfs as sytemd.service

```
sudo systemd-run --unit=<service_name> --property=Restart=on-failure --property=RestartSec=5 <binary_flie>
```