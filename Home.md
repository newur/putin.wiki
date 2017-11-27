Turn touch display by 90 degrees
- download newest raspbian image. I used the full one
- add to /boot/config.txt a new line with '**display_rotate=1**'
-- display should be rotated by 90 degree after a reboot, but touch is not in sync now
- run the command '**xinput --set-prop 'Advanced Silicon S.A. CoolTouch(TM) System' 'Coordinate Transformation Matrix'  0 1 0 -1 0 1 0 0 1**'
-- touch should work now, but will be broken again after a reboot
- create a file under /home/pi/.config/autostart/autostartFixTouchInput.sh
-- paste in the following content 

`[Desktop Entry]`
`Comment=`
`Exec=/home/pi/fixTouchInput.sh`
`Name=fixTouchInput.sh`
`Path=/home/pi`
`Type=Application`

- in the file /home/pi/fixTouchInput.sh you use the 'xinput...' command from above
- as on screen keyboard I installed matchbox-keyboard (requires restart). It is in the raspbian repository, but in a very old version. So a newer or other tool might work better.