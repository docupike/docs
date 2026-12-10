# Install and set up JDisc

The JDisc add-on is installed once per i-doit up system, then you connect it to JDisc with the setup wizard.
This page describes the installation for the cloud and for self-hosted i-doit up, and the four steps of the setup wizard.
How the bridge runs as a service is described in [i-doit up jdisc bridge](bridge.md).

## Install the add-on

### i-doit up in the cloud

!!! info
    In the SaaS version of i-doit up, add-on installation is handled by i-doit GmbH.

After the installation, **JDisc** appears in the i-doit up menu.
The license of your i-doit up must contain the add-on, see [License](../jdisc.md#license).

### Self-hosted i-doit up

The add-on runs as its own service.
An i-doit up system administrator registers it once per i-doit up system, on the command line of the i-doit up server:

```bash
bin/console docu:addons:register http://<addon-jdisc-address>/addon --force
```

The command prints `Addon synetics.jdisc is successfully registered.`
Within a few seconds, the add-on sets itself up in the background:

-   It creates the rights of the add-on and gives the admin role all rights of the add-on.
-   It connects securely to i-doit up.
-   It creates the preset profiles and the classes and categories it needs.

Only the first registration does this.
When the add-on is enabled again or updated, the rights stay as you set them.

The address of the add-on must be reachable by the bridges and by the browsers of your users.
If you know the host names of your i-doit up, set `IDOIT_UP_HOSTS` on the add-on to them, for example `IDOIT_UP_HOSTS=cmdb.example.com`.
Separate several names with commas, and use `*.example.com` for subdomains.
The add-on then refuses registrations from other addresses.
If the register command returns an error from the add-on, check that `DOCU_APP_URL` of i-doit up is a plain `http://` or `https://` address and, with `IDOIT_UP_HOSTS` set, that its host is listed.

### Manage the add-on on the command line

| Task | Command |
| --- | --- |
| Disable the add-on | `bin/console docu:addons:disable synetics.jdisc` |
| Enable the add-on | `bin/console docu:addons:enable synetics.jdisc` |
| Remove the add-on | `bin/console docu:addons:unregister synetics.jdisc` |

While the add-on is disabled, **JDisc** is not available in i-doit up.
Enabling it repeats the background setup, so enabling also repairs an incomplete setup.

After an update of the add-on, run the register command again.
Browsers load the new version of the JDisc pages the next time a JDisc page is opened.

## Set up the first bridge

Open **JDisc** in the i-doit up menu.
As long as no bridge is set up, the page shows **Set up an i-doit up jdisc bridge** with four steps: **Downloads**, **Setup & Connect**, **JDisc Server**, and **Finish**.
For further bridges, click **New i-doit up jdisc bridge** in the bridge list, which opens the same steps in a dialog.

Each step consists of numbered parts that you do one after the other.
The current part is blue, later parts are grey, and finished parts are green with a check mark.
**Next** is available as soon as all parts of the step are done; its tooltip says what is still missing.
The setup needs the right **Manage i-doit up jdisc bridges**.

### Step 1: Downloads

1.  **Name the i-doit up jdisc bridge**: enter the name of the bridge in i-doit up.
    You can change it later in the bridge settings.
2.  **Download the i-doit up jdisc bridge**: the part names the address and the WebSocket port the bridge connects to, so you can ask your firewall team to allow it.
    Click **Download the program** and choose the platform: Linux, Windows, or macOS, each for x64 or arm64.
    The program is the same for every bridge, and the Windows and macOS programs are signed.
3.  **Download the registration file**: click **Download registration file**.
    This creates the bridge and saves `i-doit-up-jdisc-bridge-registration.json`, which tells the program which bridge it is.

!!! warning "Keep the registration file like a password"
    The registration file contains the credentials of the bridge.
    A new bridge that never connects within 60 minutes is removed, and the setup starts again with this step.

If i-doit up runs over HTTP instead of HTTPS, browsers may warn that the download is not secure or block it.
Allow the download in your browser in that case.

### Step 2: Setup & Connect

1.  **Set up the bridge**: choose the **Operating system**.
    The part shows the commands for it, each with a copy button:
    -   Put the program and the registration file into one folder, because the program reads its registration file from its own folder.
    -   On Linux and macOS, make the program executable with `chmod +x`.
    -   Install the bridge as a service, for example `sudo ./i-doit-up-jdisc-bridge-linux-x64 install`.
        On Windows, run the command in a Command Prompt opened with **Run as administrator**.
    -   Optionally, install it with `--proxy` for machines that reach i-doit up only through an HTTP proxy.
2.  **Connect the bridge**: the part waits for the bridge.
    As soon as the bridge runs, the add-on registers it by itself.
    You do not enter a registration token.

If you closed the setup before the bridge ran, a running bridge that is not registered yet is listed at the top of the bridge list with **Register i-doit up jdisc bridge**.

### Step 3: JDisc Server

1.  **Configure the connection**: enter how the bridge reaches JDisc: host, user name, password, port, and an optional CA certificate.
    If the bridge runs on the JDisc server, enter `localhost` as the host.
2.  **Check the connection parameters**: click **Check connection** to test the values with the bridge.
    **Next** saves the checked connection.
    After you change a field, check again.

Add the CA certificate of JDisc so that the bridge verifies the certificate of JDisc.
Without it, the connection is encrypted but not verified.

### Step 4: Finish

The bridge is connected to i-doit up and to your JDisc server.
Under **What's next?**, choose one of four cards, then click **Finish**:

-   **Go to the bridge** opens the bridge page.
-   **Browse JDisc devices** opens the **Device list** of the bridge.
-   **Synchronize data** opens the **Start sync** dialog with the preset profiles.
-   **Run discovery** opens **Discovery Info** with the **Start discovery** dialog.

A card is grey when you do not have the rights for it.
The setup needs no class mappings: the preset profiles map the JDisc device types to i-doit up classes, and the add-on creates the classes and categories it needs.

## Further readings

-   [JDisc add-on](../jdisc.md)
-   [i-doit up jdisc bridge](bridge.md)
-   [Sync devices](syncs.md)
-   [JDisc rights](rights.md)
-   [Add-ons](../addons.md)
