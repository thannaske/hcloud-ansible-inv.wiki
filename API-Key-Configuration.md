## Environment Variables
The inventory script tries to read from the `HETZNER_CLOUD_KEY` environment variable. You may export the variable by using the following line in your `.bashrc`.

`echo "export HETZNER_CLOUD_KEY=abc" >> ~/.bashrc`

Otherwise you may append the environment variable directly at your command call.

`HETZNER_CLOUD_KEY=abc ansible -i hcloud-ansible-inv all -m ping`

Replace `abc` with your real 64 characters long Hetzner Cloud API key.

## Configuration File
tbd