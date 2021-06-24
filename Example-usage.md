You need to define the `pnap_server` resource in your Terraform configuration to be able to use it with BMC. To deploy a server, let's create a resource with the name `bmc-test-server`. This name can be anything you want, but it has to be unique. 

```
resource "pnap_server" "bmc-test-server" {
    hostname = ""
    os = ""
    type = ""
    location = ""
    ssh_keys = [""]
}
```

The `pnap_server` requires some configuration arguments that tell Terraform which type of BMC server your want to deploy. 

Required arguments are:

* `hostname` - label assigned to your server
* `os` - operating system you want to be deployed automatically with your server
* `type` - name of the server instance your want to deploy
* `location` - data center location for your server
* `ssh_keys` - one or more SSH keys for secure access to your server (password login is disabled by default)

## Example configuration

In this example, we will deploy a server of the `s1.c1.medium` instance type with the Ubuntu operating system in the Phoenix data center.

```
resource "pnap_server" "bmc-test-server" {
    hostname = "bmc-server-phoenix"
    os = "ubuntu/bionic"
    type = "s1.c1.medium"
    location = "PHX"
    ssh_keys = ["ssh-rsa AAAAB3NzaC1yc2EAAAADAQABAAABAQDF9LdAFElNCi7JoWh6KUcchrJ2Gac1aqGRPpdZNowObpRtmiRCecAMb7bUgNAaNfcmwiQi7tos9TlnFgprIcfMWb8MSs3ABYHmBgqEEt3RWYf0fAc9CsIpJdMCUG28TPGTlRXCEUVNKgLMdcseAlJoGp1CgbHWIN65fB3he3kAZcfpPn5mapV0tsl2p+ZyuAGRYdn5dJv2RZDHUZBkOeUobwsij+weHCKAFmKQKtCP7ybgVHaQjAPrj8MGnk1jBbjDt5ws+Be+9JNjQJee9zCKbAOsIo3i+GcUIkrw5jxPU/RTGlWBcemPaKHdciSzGcjWboapzIy49qypQhZe1U75 user@000.000.000.000"]
}
```

### Additional options

You can perform power action on your server by specifying `action=""` within the resource block body. This is optional. 

So, your final configuration could look something list this:

```
resource "pnap_server" "bmc-test-server" {
    hostname = "bmc-server-phoenix"
    os = "ubuntu/bionic"
    type = "s1.c1.medium"
    location = "PHX"
    ssh_keys = ["ssh-rsa AAAAB3NzaC1yc2EAAAADAQABAAABAQDF9LdAFElNCi7JoWh6KUcchrJ2Gac1aqGRPpdZNowObpRtmiRCecAMb7bUgNAaNfcmwiQi7tos9TlnFgprIcfMWb8MSs3ABYHmBgqEEt3RWYf0fAc9CsIpJdMCUG28TPGTlRXCEUVNKgLMdcseAlJoGp1CgbHWIN65fB3he3kAZcfpPn5mapV0tsl2p+ZyuAGRYdn5dJv2RZDHUZBkOeUobwsij+weHCKAFmKQKtCP7ybgVHaQjAPrj8MGnk1jBbjDt5ws+Be+9JNjQJee9zCKbAOsIo3i+GcUIkrw5jxPU/RTGlWBcemPaKHdciSzGcjWboapzIy49qypQhZe1U75 user@000.000.000.000"]

    # Optional actions
    action = "powered-on"
}
```

For a detailed list of instance type names, operating systems, locations, and available power actions visit the [Argument References](https://github.com/phoenixnap/terraform-provider-pnap/wiki/Arguments-reference) wiki page. 