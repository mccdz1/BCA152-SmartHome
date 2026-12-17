# Breadboard 1 - WROOM Smart Plug

[Wiring, upload and RainMaker pairing](../README.md) · [Firmware](src/main.c)

## RainMaker test checklist · Lab 5 pages 41–43

The smart plug firmware already enables Schedules and Scenes in [Lab5RainMaker.h](../Lab5RainMaker.h). Create the actual rules in the ESP RainMaker phone app. Keep Project 1 running until you are ready to switch boards.

### Before testing

- [ ] Power Breadboard 1 with the relay contacts COM, NO and NC empty. Breadboard 2 can stay unplugged for these tests.
- [ ] Wait for **Lab 5 Plug** to come online. If you used this same ESP32 for Project 1, restore the Lab 5 plug firmware first. A board still running Lab 5 needs no new upload.
- [ ] Check that the plug responds to the app, then leave it OFF. If both boards are running, keep the multisensor's LEVEL at or below 25% so the light automation won't turn the plug off during the test.

### Schedule · Turn the plug on

1. Open **Schedules → +** and name the schedule **Plug ON test**.
2. Set the time to two minutes from now using the phone's local time. For example, at 4:10 PM select 4:12 PM. Choose a single run if offered.
3. Under **Actions**, choose **Lab 5 Plug → Power ON**. Save and check that the schedule is enabled.
4. Wait without touching the button or power icon.

- [ ] At the scheduled time the LED came on and the app showed ON.
- [ ] Disable the test schedule after the run if it is still active.

### Scene · Turn the plug off

1. With the plug ON, open **Scenes → +** and name the scene **Lights Out**.
2. Choose **Lab 5 Plug → Power OFF** and save.
3. Tap **Lights Out** to activate it.

- [ ] One tap turned the LED off and the app showed OFF.

The scene name and OFF action are suggested for this demonstration. The separate light automation uses **Light intensity > 25 → Lab 5 Plug OFF**. The threshold is a percentage of the lab light scale.
