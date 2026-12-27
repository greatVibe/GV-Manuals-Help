# Watch Your Own Devices With Remote Surveillance

Use this guide when you want to check on one of your own devices from another
one: see its camera, hear its microphone, take a camera photo, lock Brain Talk
on it, or make it reload.

Remote Surveillance works only between devices signed in to **your own
account**. It is not a way to watch anyone else.

## Who Can Use It

Only you, from your own signed-in sessions.

- Nobody else can start, join or view a watch of your devices. That includes
  other people in your organisation, organisation owners and admins, gvadmin,
  and greatVibe or Gravient staff and support. There is no admin override, no
  support tool and no organisation setting that gives anyone else access.
- Read-only sessions, including staff read-only views, and guest sessions
  cannot use it at all.
- Each request is checked against your own signed-in session. Starting a watch
  and unlocking a device also need your passkey.
- Nothing is recorded. greatVibe starts no recording of the video, sound or
  photos. A photo is handed to your watching device once and then deleted. A
  photo that is not collected within two minutes is deleted too.
- Video and sound travel through greatVibe's media service to reach your other
  device. End-to-end encryption between your two devices is not part of this
  release.

## Turn It On For A Device

Do this on the device you want to be able to watch, for example your office
computer or a spare phone.

1. Open **Brain Talk** and sign in with your own account.
2. Open **Options** and expand **Watch my devices, camera and lock**.
3. Under **This device**, turn on what you allow:
   - **Allow video**: your other devices can see this device's camera.
   - **Allow audio**: they can hear this device's microphone.
   - **Allow photos**: they can take one camera photo at a time. It is never a
     screenshot of the screen.
   - **Allow lock**: they can lock Brain Talk on this device.
4. Press **Save with passkey** and confirm with your passkey once. One passkey
   covers every switch you changed.
5. Press **Test camera and microphone** once, and allow them in the browser.
   A device can only use the camera or microphone for a watch if the browser
   already allows it.
6. Keep Brain Talk open on this device. The pill next to **This device** shows
   what is on.

To turn things off, switch them off and press **Save changes**. Turning things
off never asks for a passkey. **Cancel** puts the switches back.

**Stealth** on this device hides Brain Talk's own "Viewed from your other
device" notice when the watching device chooses Quiet. Your browser's own
camera and microphone indicator still shows.

## Watch A Device

Do this on the device you are watching from, signed in to the same account.

1. Open **Brain Talk**, then **Options**, then **Watch my devices, camera and
   lock**.
2. Under **My devices**, find the device. Each one shows **Online** or
   **Offline**, when it was last seen, and what it allows.
3. Choose an action and confirm with your passkey:
   - **Video** or **Audio** opens a viewer. Press **Stop** or Escape to end
     it.
   - **Photo** asks the device for one camera photo and shows it within about
     30 seconds.
   - **Lock** locks Brain Talk on that device.
4. **Watch options** under each device:
   - **Quiet**: no notice on that device, only if that device has Stealth on.
   - **Let me talk back**: your microphone reaches that device during Video or
     Audio. Tick **and send my video** to send your camera too. Sending your
     video is not available with Quiet. If you talk during a Quiet watch, the
     person there will hear you.

A watch lasts up to 30 minutes. Start a new one after that.

## Lock And Unlock

Lock covers Brain Talk on that device. It does not lock the computer or phone.

- A locked device shows a full-screen lock that says it was locked from your
  other device.
- In **My devices**, a locked device shows a red **Locked** pill, and its
  **Lock** button becomes **Unlock**.
- Unlock from your other device: press **Unlock** and confirm with your
  passkey. The device unlocks within about 10 seconds.
- Or unlock at the device itself: press **Unlock with passkey** on the lock
  screen.
- A lock stays in place if Brain Talk on that device is reloaded.

## Reload A Device's Brain Talk

Use **Reload page** when you want one of your devices to load the latest
version of greatVibe, for example after an update.

- Reload needs no passkey, because it shows you nothing.
- The device shows "Reloading to get the latest version in 5 seconds" with a
  **Not now** button. Anyone at that device can put the reload off.
- The device reloads within about 15 seconds of your press.
- A device is asked to reload at most once every 30 seconds. Pressing again
  sooner sends nothing new, and the row says so.

## When A Photo Does Not Arrive

The watching device shows why, using what the other device reported:

| Message | What to do |
| --- | --- |
| The browser does not allow the camera yet | On that device, press **Test camera and microphone** once and allow the camera. |
| Brain Talk is in the background on that device | Phones block the camera while Brain Talk is not in front. Bring Brain Talk to the front there. |
| The camera is being used by another app | Close the other app's camera, then try again. |
| That device has no camera Brain Talk can use | Use a device with a camera. |
| No photo came back | The device may be asleep, offline, or have Brain Talk closed. |

## Viewing History

Open **Viewing history** at the bottom of the section to see what happened:
switch changes, watches started and stopped, photos, locks, unlocks, reloads
and refused attempts. It holds no video, sound or photos. Only you can read
it. It shows recent activity, and a greatVibe update can clear it.

## Limits

- Keep Brain Talk open on the watched device. A background tab can be slowed
  by the browser, and a closed tab cannot be watched.
- A screenshot of the screen cannot be taken remotely. Browsers need someone
  at the device to choose what to share.
- You can turn this on for up to eight devices.
- After some greatVibe updates a device may say it is no longer enrolled. Turn
  its switches on again and press **Save with passkey** on that device. Until
  then it does not appear in **My devices** and cannot be reloaded remotely.
- Listening to or recording other people may be regulated where you are.
  Check the law before you watch a device that other people use.
