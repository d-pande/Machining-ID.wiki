First look thru ‘sudo raspi-config’ and enable certain settings

*Not all steps may be necessary

1. Be able to ssh into the pi’s terminal
    1. https://www.youtube.com/watch?v=w6OsICbnJbA
2. Be able to pull from GitHub using ssh
    1. https://docs.github.com/en/developers/overview/managing-deploy-keys - just follow this honestly
    2. Generate the key
        1. https://docs.github.com/en/authentication/connecting-to-github-with-ssh/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent#generating-a-new-ssh-key
        2. use the legacy encryption (id_rsa)
            1. ssh-keygen -t rsa -b 4096 -C "[your_email@example.com](mailto:your_email@example.com)”
    3. add the key to the repo by logging into GitHub on the pi or using pastebin
3. Clone github repository
    1. Manually add credentials.py file
4. Show Raspbian Pi Desktop on startup
    1. https://github.com/libretro/ludo/issues/383 - followed this to update the kernel (didn’t have to change /boot/config.txt)
    2. enables Full KMS support on RPi 4
5. Get keypad.py to work (fix ‘Unable to find any valuable Window provider’S error)
    1. https://stackoverflow.com/questions/66906476/sdl2-could-not-create-window-no-available-video-device
    2. permanently set the DISPLAY environment variable on the pi terminal
        1. added export command in ‘~/.bash_profile’
    3. or just run ‘DISPLAY=:0.0 python keypad.py’ each time
6. Make the app look nice on the pi
    1. Hide top task bar to 0px when not using (in panel settings)
    2. Hide top task bar when not using (in panel settings)
    3. uncomment Window.maximize() in keypad.py on py
7. Fix double tap issue
    1. go to ~/.kivy/config.ini
    2. edit the input section to only say `mouse = mouse` (may disable multitouch)
8. Setup easy startup
    1. Add StartKeypad.sh to desktop
    2. file editor —> edit —> preferences —> open files with single click
    3. file editor —> edit —> preferences —> don’t ask options on launch executable file
9. Clean up desktop
    1. Removed trash icon from desktop 
    2. Moved Machining-ID repo to Documents folder
    3. Change background image