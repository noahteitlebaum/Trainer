# Trainer Tracker

A web app for indoor rides on a **Magene T100** trainer. It shows live power, cadence, speed, distance, heart rate and calories on an iPhone. Choose **Noah** or **Jake** before riding (their weight is used for the speed estimate), and send finished rides to Strava.

The app is one file, `index.html`, hosted free on GitHub Pages.

## What you need

- An iPhone with **Bluefy** (from the App Store), a free browser that can use Bluetooth. Safari can't.
- A Magene T100 trainer
- Optional: a heart rate monitor, such as a Garmin Forerunner 255, a Fitbit Air or any Bluetooth chest strap
- Optional: a Bluetooth cadence sensor, because the T100 doesn't measure cadence

## Setup

1. **Host it:**
   - In this GitHub repository, open **Settings → Pages**.
   - Set **Source** to **Deploy from a branch**, choose **main** and **/(root)**, then click **Save**.
   - After a minute the app is live at `https://<username>.github.io/<repo>/`.
2. **Open it:** Open that link in **Bluefy** on the iPhone.
3. **Watch heart rate:**
   - **Garmin Forerunner 255:** before each ride, hold **UP**, go to **Health & Wellness → Wrist Heart Rate → Broadcast Heart Rate** and press **START**. Press **STOP** afterwards to save battery.
   - **Fitbit Air:** in the Google Health app, tap **Fitbit Air**, go to **Share heart rate** and turn on **Always visible**.
4. **Riders:** Tap the name at the top left and enter both Noah's and Jake's weight.

To update the app, upload a new `index.html` to the repository and reload the page in Bluefy.

## Riding

1. Close Zwift and the Magene app, because the trainer allows only one Bluetooth connection at a time.
2. Start pedalling to wake the trainer.
3. Tap **Sensors → Connect device** and pick the T100. Repeat for your watch or cadence sensor. The list only shows trainers, bike sensors and watches.
4. Tap the name at the top left to choose who's riding.
5. Tap **Start ride**, then **Pause** and **Finish** when you're done.

Tap **Hide time & distance** under the tiles if you'd rather not watch the clock. The ride still records both, and the summary shows them at the end.

## FTP ramp test

Tap **FTP test** at the top to measure FTP, the power you could hold for about an hour.

1. Pick the rider first by tapping the name at the top left.
2. Set the start power (default 100 W) and the step (default +20 W every minute), then tap **Start FTP test**.
3. After a 5-minute easy warm-up, the target rises every minute with a beep. Use your gears and effort to match it, because the T100 can't change the resistance for you.
4. Keep going until you can't hold the target. The test ends by itself if you stay more than 10 W under the target for 10 seconds in a row. The first 10 seconds of each step don't count, so you have time to shift up. You can also tap **End test**. Tap **Skip warm-up** to go straight to the ramp.

Your FTP is 75% of your best 1-minute power, and the app reads it out loud when the test ends. If the test ends within the first minute of the ramp, the app uses your best shorter stretch instead and marks the result as a rough estimate. The result shows W/kg and your 7 training zones, and it's saved to the rider's profile. Then cool down, finish, and send the ride to Strava as usual.

## Sending a ride to Strava

On the ride summary, tap **Send to Strava**:

1. Save the file. If the iPhone share menu opens, choose **Save to Files**.
2. On Strava's upload page, tap **Choose file**, pick the ride, then **Save & View**. If the page didn't open by itself, tap **Step 2**.

Automatic uploads need a paid Strava subscription for API access, so the app uses Strava's free manual upload instead.

## How the numbers work

| Metric | Source |
|---|---|
| Power | Sent directly by the T100 |
| Speed and distance | Estimated from power and the rider's weight, like Zwift does (about 200 W ≈ 34 km/h) |
| Cadence | From a Bluetooth cadence sensor, if one is connected |
| Heart rate | From a Bluetooth heart rate monitor, such as a Garmin, Fitbit Air or chest strap |
| Calories | About 1 kcal per kJ of work |

Power, cadence, speed and heart rate on screen are 3-second averages. Rides are recorded every second.

## Troubleshooting

| Problem | Fix |
|---|---|
| "This browser can't use Bluetooth" | Open the link in Bluefy, and allow Bluetooth under iPhone **Settings → Bluefy**. |
| Trainer not in the list | Pedal to wake it, and close Zwift and the Magene app. |
| Watch not in the list, or no heart rate | Turn on heart rate broadcast on the watch first (see Setup). If it's still missing, tap **Show all Bluetooth devices** under Connect device. |
| Fitbit connects but shows no heart rate | Turn on **Always visible** in Google Health, and wear the band snugly. |
| Want to try it without the trainer | Add `?demo` to the end of the link to see fake ride data. |
