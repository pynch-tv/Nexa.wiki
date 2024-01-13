There are a couple of common issues folks run into. I try to fix them/accept PR's when possible, but some things need to be fixed by users.

Here are some common issues and workarounds:

# Permissions (AddressAccessDeniedException)
Nexa requests namespace registration to a particular group of users. A reservation gives those users the right to create services that listen on that portion of the namespace. Reservations are URL prefixes, meaning that the reservation covers all subpaths of the reservation path.

When a reservation is not made for a specified port (or user), the following error occurs In red):

![Screenshot 2024-01-12 212920](https://github.com/pynch-tv/Nexa/assets/4082369/5e433136-6cf2-4935-a372-3319b0f04788)

By default installation Nexa runs on port `8080 `and during installation (as administrator) a reservation is made for every users:

`netsh.exe http add urlacl url=http://+:8080/ user=everyone sddl="D:(A;;GX;;;AU)"`

If (for some reason) this reservation is no longer available in the system, you have to issue the above command in a Windows Command Prompt, started as Administrator

![Screenshot 2024-01-12 213417](https://github.com/pynch-tv/Nexa/assets/4082369/787317b8-02a5-46bc-a721-70e0fa2ec32a)

Then copy: `netsh.exe http add urlacl url=http://+:8080/ user=everyone sddl="D:(A;;GX;;;AU)"` and paste in the Command Prompt.

![Screenshot 2024-01-12 213512](https://github.com/pynch-tv/Nexa/assets/4082369/4d838ffe-b0c8-49a4-8cdc-bad290eb4118)

# No Servers discovered in the network

But you are sure they are there, but on another network. Your machine probably has multiple Ethernet adapters and by default the first address is taken by Nexa.

![Screenshot 2024-01-12 214000](https://github.com/pynch-tv/Nexa/assets/4082369/73921e6c-fe54-4532-8aaa-6eecfd57affe)

Open the shortcut on the desktop (or create it) and go to the `Properties` and add `ip <your-ip>` (in this example `ip 10.10.10.152`)

![Screenshot 2024-01-12 214911](https://github.com/pynch-tv/Nexa/assets/4082369/53846dea-a23e-4eb5-9e5e-88bed39bd823)

Hopefully Nexa will be binding to the right ip address able to discover the servers.

# Clip not found

EVS clip id's can get very funky: `4v#45{` - not very web friendly as part of the Url. So don't forget to `url encode` the arguments. The given example becomes `4v%2345%7B`