# Usage on Sailfish OS

Use of gols in Sailfish OS currently requires USB OTG adapter and the watch needs to be connected with the USB cable to the phone to be able to synchronize.

1. Install pip dependencies
    1. Install pip if not installed already
    ```
    devel-su pkcon install python3-pip
    ```
    2. Install beatifulsoup and cloudscraper python packages
    ```
    pip install --user beautifulsoup4 cloudscraper
    ```

2. Get gols source codes from GitHub
    1. Create directory for gols
    ```
    mkdir ~/Documents/gols
    ```
    2. Download sources from GitHub
    ```
    curl -o ~/Documents/gols/gols.py https://raw.githubusercontent.com/miikasda/gols/master/gols.py
    curl -o ~/Documents/gols/gols.json https://raw.githubusercontent.com/miikasda/gols/master/gols.json
    ```

3. Edit the configuration (json) file

    Edit the configuration file with `vi ~/Documents/gols/gols.json` and change the username and password fields to match your Garmin Connect account. Directories paths should work with the following config:
    ```
    {
    "username":"john@example.com",
    "password":"MyPassword",
    "fastSync":true,
    "directories":
      [
        "/run/media/defaultuser/disk/GARMIN/ACTIVITY",
        "/run/media/defaultuser/disk/GARMIN/MONITOR"
      ]
    }
    ```
    After this you can test manually that synchronization works with `python3 ~/Documents/gols/gols.py`

4. Optional: Set automatical sync after watch mount by creating systemd service

    This allows to synchronize all files straight always when the watch is mounted

    1. Create the systemd service file with `devel-su vi /etc/systemd/system/gols.service` and insert following:
    ```
    [Unit]
    Description=Run gols.py on watch mount
    Requires=run-media-defaultuser-disk.mount
    After=run-media-defaultuser-disk.mount
    
    [Service]
    ExecStart=/home/defaultuser/Documents/gols/gols.py
    User=defaultuser
    
    [Install]
    WantedBy=run-media-defaultuser-disk.mount
    ```
    2. Make gols script executable
    ```
    chmod +x ~/Documents/gols/gols.py
    ```
    3. Start the systemd service
    ```
    devel-su systemctl start gols.service
    devel-su systemctl enable gols.service
    ```