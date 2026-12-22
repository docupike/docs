# Set up JDisc

You connect the JDisc add-on to JDisc with the setup wizard.
This page describes the four steps of the setup wizard.
How the bridge runs as a service is described in [i-doit up jdisc bridge](bridge.md).

The add-on sets itself up in i-doit up without a step of yours:

-   It creates the rights of the add-on and gives the admin role all rights of the add-on.
-   It creates the preset profiles and the classes and categories it needs.

Later updates of the add-on keep the rights as you set them.

## Set up the first bridge

Open **JDisc** under **Add-ons** in the navigation.
As long as no bridge is set up, the page shows **Set up an i-doit up jdisc bridge** with four steps: **Downloads**, **Setup & Connect**, **JDisc Server**, and **Finish**.
For further bridges, click **New i-doit up jdisc bridge** in the bridge list, which opens the same steps in a dialog.

Each step consists of numbered parts that you do one after the other.
The current part is blue and marked **Current step**, later parts are grey and marked **Next**, and finished parts are green with a check mark and marked **Done**.
A part that waits for the bridge is yellow, pulses, and is marked **Waiting**.
**Next** is available as soon as all parts of the step are done.
In Step 1, its tooltip says what is still missing.
The address of the page keeps the step and the bridge, so the name is kept after a reload.
The downloads are reset, so download both files again before you click **Next**.
If you open **JDisc** under **Add-ons** again before the bridge has connected, the setup shows Step 1 with an empty name.
The setup needs the right **Manage i-doit up jdisc bridges**.

### Step 1: Downloads

1.  **Name the i-doit up jdisc bridge**: enter the name of the bridge in i-doit up.
    You can change it later in the bridge settings.
2.  **Download the i-doit up jdisc bridge**: the part names the address and the WebSocket port the bridge connects to, so you can ask your firewall team to allow it.
    Click **Download the program** and choose the platform: Linux, Windows, or macOS, each for x64 or arm64.
    The program is the same for every bridge, and the Windows and macOS programs are signed.
3.  **Download the registration file**: click **Download registration file**.
    This creates the bridge and saves `i-doit-up-jdisc-bridge-registration.json`, which tells the program which bridge it is.
    **Download it again** saves the file of the same bridge again and does not create a new bridge.

![Step 1 "Downloads" of the setup with the bridge name entered and marked "Done", the current part "Download the i-doit up jdisc bridge" with the button "Download the program", the grey part "Download the registration file" marked "Next", and the unavailable button "Next".](../../img/admin/jdisc/jdisc-setup-step1.png)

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

![Step 2 "Setup & Connect" of the setup with the part "1. Set up the bridge" marked "Done", the operating system "Linux x64", and the commands to put both files into one folder and to make the program executable, each with a copy button.](../../img/admin/jdisc/jdisc-setup-step2.png)

If you closed the setup before the bridge ran, a running bridge that is not registered yet is listed at the top of the bridge list as _i-doit up jdisc bridge … is running and waits for registration_, with **Register i-doit up jdisc bridge**.

### Step 3: JDisc Server

1.  **Configure the connection**: enter how the bridge reaches JDisc: host, user name, password, port, and an optional CA certificate.
    If the bridge runs on the JDisc server, enter `localhost` as the host.
    The bridge needs JDisc Discovery 5.0 (build 5276) or later.
2.  **Check the connection parameters**: click **Check connection** to test the values with the bridge.
    **Next** saves the checked connection.
    After you change a field, check again.

![Step 3 "JDisc Server" of the setup with the part "1. Configure the connection" marked "Done", the note on the required JDisc version and permissions, and the fields "Host address", "User name", "Password" with a saved password, and "Port".](../../img/admin/jdisc/jdisc-setup-step3.png)

Add the CA certificate of JDisc so that the bridge verifies the certificate of JDisc.
Without it, the connection is encrypted but not verified.

### Step 4: Finish

The bridge is connected to i-doit up and to your JDisc server.
Under **What's next?**, choose one of four cards, then click **Finish**:

-   **Go to the bridge** opens the bridge page.
-   **Browse JDisc devices** opens the **Device list** of the bridge.
-   **Synchronize data** opens the **Start sync** dialog with the preset profiles.
-   **Run discovery** opens **Discovery Info** with the **Start discovery** dialog.

![Step 4 "Finish" of the setup with the message that the bridge is connected, the part "1. What's next?" with the cards "Go to the bridge", "Browse JDisc devices", "Synchronize data", and "Run discovery", and the buttons "Back" and "Finish".](../../img/admin/jdisc/jdisc-setup-step4.png)

A card is grey when you do not have the rights for it.
The setup needs no class mappings: the preset profiles map the JDisc device types to i-doit up classes, and the add-on creates the classes and categories it needs.

## Further readings

-   [JDisc add-on](../jdisc.md)
-   [i-doit up jdisc bridge](bridge.md)
-   [Sync devices](syncs.md)
-   [JDisc rights](rights.md)
-   [Add-ons](../addons.md)
