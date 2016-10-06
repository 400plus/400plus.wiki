These are the enhancements and extensions that `400plus` provides.

# Safety Shift #

Safety shift is a nice feature from our camera, used to avoid under/over-exposures in `Tv` and `Av` modes, when the metered exposure exceeds the limits of the lens and/or the camera.

In `Tv` mode, the camera will lower the shutter speed set by the user, when the scene require an aperture larger than the lens can provide; and it will raise the shutter speed set by the user, when the scene requires an aperture smaller than the lens can provide. In `Av` mode, safety shift will override the aperture set by the user, when the scene requires a shutter speed out of the range provided by the camera.

Safety shift is controlled with the "Safety Shift" switch in the [parameters page](User-Guide%3A-The-Menu#parameters-page) at [the menu](User-Guide%3A-The-Menu).

# Spot Metering Mode #

The spot metering mode is similar to the _standard_ partial metering mode, but the area included in the metering is smaller (approx. 3.5% of the center of the viewfinder, vs. partial metering at approx. 9% of the center of the viewfinder). It works quite well when needed.

To enable the spot metering mode, enter the metering mode selection dialog (press the `METERING` button from the main dialog) and then press `DP`; enter that dialog again, and select any other metering mode, to disable the spot metering mode.

# Custom White Balance #

The custom white balance option uses the color temperature configured in the "Color Temp. (K)" item from the [parameters page](User-Guide%3A-The-Menu#parameters-page) at [the menu](User-Guide%3A-The-Menu) (notice also that changing that value in the menu also sets the white balance to custom, automatically).

To enable the custom white balance, enter the white balance selection dialog (press the `WB` button from the main dialog) and then press `DP`; enter that dialog again, and select any other white balance, to disable the custom white balance.

# Named Color Temperatures #

The named color temperatures menu extends the functionality of the custom white balance menu: instead of having to remember several color temperatures for different situations, you can store up to sixteen values here, and assign a name to each one. To set one of the available color temperatures, just press `SET`; use `RIGHT` and `LEFT` to change its value, and `JUMP` to rename it.

_**Note**_: Default names for the named color temperatures are assigned the first time you enter this menu, using the language configured in `400plus` at that moment; you will probably want to set the language before entering this menu for the first time.

# AF-Pattern Selection #

`400plus` offers a range of additional AF-Pattern selections, instead of just the two (Manual AF point selection, and Automatic AF point selection) which are included standard in the camera. These additional AF-Pattern selections provide a wide range of multi-point selection patterns, using different combinations of the 9 focus points, for some creative AF capabilities.

To use the additional AF-Pattern selections during shooting, press the `ZOOM IN` button to enter the standard "AF-Point Selection" dialog, then press the `ZOOM IN` button again to enter the new "AF-Pattern Selection" dialog. Use the `UP`, `DOWN`, `LEFT`, `RIGHT`, and `SET` buttons there to move around the different AF-Patterns available. Half-press the shutter-release button to exit the dialog.

# Extended Exposure Compensation #

On the [parameters page](User-Guide%3A-The-Menu#parameters-page) at [the menu](User-Guide%3A-The-Menu), `400plus` allows to override the default ±2EV limit up to ±6EV on the following parameters:

|_**Item**_|_**Parameter**_|
|:---------|:--------------|
|Av comp|Standard exposure compensation|
|AEB|Separation for the auto exposure bracketing|
|Flash comp|Flash exposure compensation|

# Flash Configuration #

Flash can be completely disabled, and it will not fire even if has been raised, using the "Flash" > "Disable flash" option in the [parameters page](User-Guide%3A-The-Menu#parameters-page) at [the menu](User-Guide%3A-The-Menu).

# Extended ISOs #

Extended (or intermediate) ISOs allow for finer-grained (1/8 EV) control of the ISO parameter for the creative modes.

Extended ISOs are available at the "ISO" item in the [parameters page](User-Guide%3A-The-Menu#parameters-page) at [the menu](User-Guide%3A-The-Menu); you can also use extended ISOs with the `TRASH` or `JUMP` buttons, if configured (see [configuring buttons](User-Guide%3A-Configuration#configuring-buttons)).

## Configuring Extended ISOs ##

The "Digital ISO step" entry in the [settings page](User-Guide%3A-The-Menu#settings-page) at [the menu](User-Guide%3A-The-Menu) controls the size of the step ("1/8 EV", "1/4 EV", or "1/2 EV") used by `400plus` for extended ISOs.

## Some notes about extended ISOs ##

  * When using extended ISOs, the camera will not always display the correct ISO value; for example, an image shot at `ISO-3000` will show as `ISO-3200` during the review. This is a limitation of the original firmware.

  * _Non-standard_ ISO values are software-only calculated values, and technically offer little to no gain over shooting at the standard _base_ ISO values and later post-processing the image. They can be useful, however, when there is no time for any post-processing.

  * The _missing_ `ISO-3200`. Previous versions of `400plus` supported `ISO-3200`; or more precisely, it _appeared_ to support it: while the camera displayed "`3200`" as the ISO value, images where actually being shot at `ISO-3000`. Recent versions of `400plus` correct this bug, and only values up to `ISO-3000` are supported now. Note, thus, that _an image shot at the 'new' `ISO-3000` will be exactly the same as if shot with the 'old' `ISO-3200`_.

# AutoISO #

`400plus` has support for AutoISO in creative modes, using our own algorithms. It works by reading the measurements that the camera makes, when you half-press the shutter button, and changing the ISO value accordingly. The behavior of AutoISO is different for each creative mode, but the idea is roughly the same: use the lowest possible ISO to maintain a suitable speed or aperture.

To enable AutoISO, enter the ISO selection dialog (press the `ISO` button from the main dialog) and then press `DP`; enter that dialog again, and select any other ISO value, to disable AutoISO. Alternatively, AutoISO can be configured in the "AutoISO" sub-menu in the [parameters page](User-Guide%3A-The-Menu#parameters-page) at [the menu](User-Guide%3A-The-Menu):

|_**Item**_|_**Description**_|
|:---------|:----------------|
|Enabled|When active (set to "Yes"), AutoISO is enabled.|
|Min ISO|Minimum ISO value that AutoISO will use.|
|Max ISO|Maximum ISO value that AutoISO will use.|
|Min Tv|Minimum shutter speed that AutoISO will try to maintain.|
|Max Av|Maximum aperture (relative to maximum aperture supported by the lens) that AutoISO will try to maintain.|
|Relaxed|When active (set to "Yes"), AutoISO in M mode will allow larger exposure deviations.|

## AutoISO In `Av` mode ##

The intention of AutoISO in `Av` mode is to use the lowest possible ISO that ensures no motion blur.

In normal `Av` mode, the user selects ISO and aperture, and the camera decides the shutter speed according to the scene. But when AutoISO is active, `400plus` will always try to use the lowest possible ISO value (as configured by "Min ISO"), unless the shutter speed gets too low (as configured by "Min Tv"); when that happens, `400plus` will automatically raise the ISO value (up to "Max ISO") as needed.

Please, note that when both Safety Shift and AutoISO are enabled, the camera could drop shutter speed below the configured "Min Tv", if "Max ISO" is reached, in order to maintain a correct exposure.

## AutoISO In `Tv` mode ##

In `Tv` mode, the intention of AutoISO is to use the lowest possible ISO that ensures an acceptable depth of field.

In `Tv` mode, AutoISO will try to keep ISO as low as possible (as configured by "Min ISO"), unless the scene requires an aperture larger than desired (as configured at "Max Av"); then, AutoISO will raise the ISO value (up to "Max ISO") as needed.

Please, note that the "Max Av" parameter is the _difference_ between the maximum aperture supported by your lens and the maximum aperture that AutoISO will allow before raising the ISO value: for example, on a f/4 lens, setting "Max Av" to +1EV means that AutoISO should raise the ISO whenever the camera sets an aperture of f/5.6 or greater. On a zoom lens with a variable maximum aperture, "Max Av" is always based on the maximum aperture supported by your lens at each moment.

In `Tv` mode, it is perfectly possible to combine both Safety Shift and AutoISO at the same time: when AutoISO can no longer increase the ISO value, the camera will use a larger aperture, and when the lens' maximum aperture is reached, Safety Shift will force a longer exposure time.

## AutoISO In `P` mode ##

In `P` mode, AutoISO _tries_ to behave just like in `Av` mode, and will raise the ISO value to keep a minimum shutter speed; but, as the camera decides both aperture and shutter speed in this mode, there is no guarantee that raising the ISO will increase shutter speed: it tends to work correctly for small values of "Min Tv", but for larger values the camera usually decides to close the diaphragm instead of selecting a faster shutter speed.

## AutoISO In `M` mode ##

In `M` mode, the behavior of AutoISO is completely different to other modes: in this case, the user selects both the aperture and the shutter speed, and `400plus` will set the most suitable ISO value to match the scene.

If the "Relaxed" parameter is active (set to "Yes"), AutoISO will allow larger exposure deviations (±2EV), before raising or lowering the ISO value, instead of the default ±1EV. Use this option if you plan to use advanced metering techniques, such as the [zone system](http://en.wikipedia.org/wiki/Zone_System).

You can change the exposure compensation in `M` mode, if the "Use D-Pad" option is active (set to "Yes"), using the `LEFT` and `RIGHT` keys while looking through the viewfinder.

If you change the exposure time up to the `BULB` mode while AutoISO is active, your camera will emit a short beep, and `400plus` will disable AutoISO, and set the ISO parameter to a fixed value of 100.

# ISO In Viewfinder #

When the "Use D-Pad" option is active (set to "Yes"), and if the camera is set in any creative mode, you can change the ISO value while looking through the viewfinder:

  * Set the camera to `M` or `Tv` mode.
  * Look through the viewfinder, half-press the shutter button, and release it; you should now see the current measurements (shutter speed, aperture...).
  * Now press the `LEFT` and `RIGHT` buttons to change the ISO value (or `UP` just to display it); while the button is kept pressed down, the new value will be displayed in the viewfinder, in the same place where shutter speed is normally shown.

In `P` and `Av` modes, ISO can also be changed through the viewfinder, but its value is displayed in the "burst counter" (the single-digit number, at the far right of your viewfinder, that shows the number of shots remaining for a burst), using the following codes:

|_**Burst counter**_|_**ISO value**_|
|:------------------|:--------------|
|1 | 100|
|2 | 200|
|4 | 400|
|8 | 800|
|9 |1600|

_**Note**_: When custom function "_01 - SET button/Cross keys funct._" is set to "_4 : Cross keys:AF frame Selec._", this feature will remain disabled.

# Fixed exposure for `M` mode #

While in `M` mode, `400plus` allows you to 'fix' the exposure to a certain value, and keep it stable even if you change the aperture or the exposure time: when you change on of those two values, `400plus` will automatically change the other one, in the opposite direction.

For example, suppose you set the camera to 1/100s and f/4.0 and then activate this feature. Now, if you change the exposure time to 1/50s, the aperture will jump to f/5.6; and if you change the aperture to f/2.8, the shutter speed will jump to 1/200s.

To use this feature, the "Use D-Pad" option must be active (set to "Yes"); then, look through the viewfinder and press the `SET` button. Now you can use the front wheel to change both the exposure time and the aperture at the same time, while the exposure is maintained fixed. Press the `SET` button again to disable this feature, just wait until the camera stops measuring the scene (speed and aperture will disappear from the viewfinder).

# Quick exposure for `M` mode #

The Quick Exposure for `M` mode is intended to help you to find a 'good enough' exposure while in `M` mode; this feature is just like giving a quick peek into `P` mode.

To use this feature, the "Use D-Pad" option must be active (set to "Yes"); then, look through the viewfinder and hold down the `DOWN` button. Notice how the exposure and aperture change, and how the exposure indicator (both in the main display and the viewfinder) shows now a value of 0 EV.

For technical reasons, the camera must be `measuring` for Quick Exposure to work; just ensure that the viewfinder is active (half-press the shutter button otherwise) previous to using this feature.

Once Quick Exposure has set an exposure time and an aperture, you can release the `DOWN` button, and take a photograph or adjust those parameters to meet your needs.

## Configuring Quick Exposure ##

There are some configuration options at the "Config. Quick Exposure" item in the [settings page](User-Guide%3A-The-Menu#settings-page) at [the menu](User-Guide%3A-The-Menu):

|_**Item**_|_**Description**_|
|:---------|:----------------|
|Min. Tv|Minimum shutter speed targeted|
|Weighting|Weighting method used|

As long as there is enough light in the scene, Quick Exposure will maintain an exposure time shorter than the "Min. Tv" value. But on low light conditions, when even opening the diaphragm to its widest aperture is not enough, Quick Exposure will use longer exposure times to avoid underexposure. Ideally, you might want to set "Min. Tv" to a value around 1 divided by the focal length of your lens.

On bright scenes, the "Weighting" functions controls which exposure parameter (from shutter speed and diaphragm aperture) must be favored to adjust the exposure. When this parameter is set to "Tv", Quick Exposure will tend to use shorter exposure times; use this value for action scenes, for example. When this parameter is set to "Av", Quick Exposure will tend to use smaller apertures; use this value to achieve a greater depth of field. Finally, when set to "None", Quick Exposure will balance between using shorter exposures and smaller apertures.

# Multi-spot metering #

Multi-spot metering is best explained in this [guide from Canon](http://www.learn.usa.canon.com/resources/articles/2011/multispot_metering_markiii_cameras_article.htmlp); basically, it allows you to take more than one metering for a scene, and take a photograph using the average exposure. Multi-spot metering is always active, and does not need to be explicitly enabled by the user, but in only works in `P`, `Tv`, and `Av` modes. The "Use D-Pad" option must be active (set to "Yes") to use this feature.

To use multi-spot metering, follow this procedure:

  * Set the camera to one of `P`, `Tv`, `Av` modes.
  * Look through the viewfinder, and take a measurement (just half-press the shutter button, so the viewfinder lights up).
  * Now, while looking through the viewfinder, press the `DOWN` button; you'll hear a beep, and `400plus` will register that measurement.
  * Repeat this procedure to add as many readings as you need; after each reading is registered, the "burst counter" in the view finder will display the number of readings registered (notice that, while the counter has a upper limit of 9, `400plus' does not have a limit on the number of readings you can register).
  * If you want to delete the last reading, just press the `DOWN` button and hold it for two seconds; you'll hear another beep confirming the delete.
  * Once you have taken enough readings, press the `SET` button (keep looking through the viewfinder); `400plus` will set your camera to `M` mode, with the aperture and shutter speed set to the average of the apertures and shutter speeds from the readings registered.
  * Take a photograph, and `400plus` will automatically revert back to the `P` / `Av` / `Tv` mode you where using.

# RAW Support For Scene Modes #

While in one of the scene modes, use the `AV` button to toggle between the following image type settings: `JPEG`, `RAW`, and `JPEG+RAW`. Notice that quality and size are changed to "HIGH+L" each time this option is used, by requirements of the original firmware.

# IR Settings #

There are also some settings related to an infrared remote controller in the [parameters page](User-Guide%3A-The-Menu#parameters-page) at [the menu](User-Guide%3A-The-Menu):

|_**Item**_|_**Description**_|
|:---------|:----------------|
|IR remote enable|When active (set to "Yes"), will allow the use of an IR remote; when set to "No", camera will ignore an IR remote.|

_**Note:**_ Due to a technical limitation, the camera cannot lock the mirror up while using an infrared remote controller; thus `400plus` will disable the MLU custom function when an IR remote is active.

# Shortcuts #

While the camera is displaying the main dialog, `400plus` can assign special actions to the (otherwise unused) `JUMP` and `TRASH` buttons.

_**Note:**_ Due to a technical limitation, shortcuts are disabled when custom function C.Fn 01 is set to "4:Cross keys: AF frame selec.".

## Assigning Shortcuts ##

Use the [the button configuration menu](User-Guide%3A-Configuration#configuring-buttons) to assign a shortcut to the `JUMP` and `TRASH` buttons; the following shortcuts are available:

* Repeat last script
* Better DISP button
* Intermediate ISO
* Mirror lock-up
* Flash on/off
* AEB

## Using Shortcuts ##

The "Repeat last script" shortcut just executes again the last script that was executed before; the other shortcuts behave a bit different:

* The button assigned to the shortcut must be held down for the shortcut to be active; as soon as the user releases the assigned button, the shortcut finishes, and the camera behaves normally.
* Use the `LEFT`, `RIGTH`, `UP`, `DOWN`, and `SET` buttons to operate the shortcut (each shortcut gives a different meaning to each button, see below for a detailed explanation).
* In the main display, instead of the number of remaining shots in the card, `400plus` will show the name of the active shortcut; and instead of the `ISO` value, `400plus` will display some info about the active shortcut (see below for details).

## Better DISP button ##

Use this shortcut to quickly change the display's brightness. The "DISPL" text is shown instead of the number of remaining shots available; and the current display level (from 1 to 7) is shown instead of the `ISO` value. Use the following buttons to operate this shortcut:

* `LEFT`: Reduce brightness.
* `RIGHT`: Increase brightness.
* `UP`: Increase brightness to the maximum.
* `DOWN`: Decrease brightness to the minimum.

## Intermediate ISO ##

Use this shortcut to quickly change the `ISO` value, including intermediate values. The "ISO" text is shown instead of the number of remaining shots available. Use the following buttons to operate this shortcut:

* `LEFT`: Decrease `ISO` one step.
* `RIGHT`: Increase `ISO` one step.
* `UP`: Increase `ISO` to the next native value.
* `DOWN`: Decrease `ISO` to the next native value.
* `SET`: Toggle AutoISO.

## Mirror lock-up ##

Use this shortcut to quickly configure the mirror lock-up feature. The "MLU" text is shown instead of the number of remaining shots available; and the current status of the feature ("On" / "Off") is shown instead of the `ISO` level. Use the following buttons to operate this shortcut:

* `SET`: Toggle mirror lock-up on / off.

## Flash on/off ##

Use this shortcut to quickly configure the flash in your camera. The "FLASH" text is shown instead of the number of remaining shots available; and the current status of the flash plus the synchronized curtain ("On" / "Off" / "2nd") is shown instead of the `ISO` level. Use the following buttons to operate this shortcut:

* `LEFT`: Decrease flash exposure compensation one step.
* `RIGHT`: Increase flash exposure compensation one step.
* `UP`: Increase flash exposure compensation to the next full stop.
* `DOWN`: Decrease flash exposure compensation to the next full stop.
* `SET`: Toggle flash on / off.
* `AV`: Toggle 2nd curtain on / off (when flash is on).

## AEB ##

Use this shortcut to quickly configure the AEB feature from your camera. The "AEB" text is shown instead of the number of remaining shots available; and the current separation is shown instead of the AEB symbol. Use the following buttons to operate this shortcut:

* `LEFT`: Decrease the AEB one step.
* `RIGHT`: Increase AEB one step.
* `UP`: Increase AEB to the next full stop.
* `DOWN`: Decrease AEB to the next full stop.
* `SET`: Toggle AEB on / off.

## The DISP button ##

When the "Better DISP button" is active (set to "Yes") in the [settings page](User-Guide%3A-The-Menu#settings-page) at [the menu](User-Guide%3A-The-Menu), the `DISP` button can also act as a shortcut, but with some differences:

* Only the "Better DISP button" shortcut is available.
* The `DISP` button must not be held down, just pressed and released once.
* After adjusting the desired display brightness, press `SET` to exit the shortcut.

# Standard Initialization #

To temporarily switch `400plus` completely off (for example, if you believe `400plus` is making your camera act weird), just press the `TRASH` button while the camera is powering on; the blue LED will not flash, and the camera will act as if `400plus` had never been installed. Notice that this change is not permanent, and you must hold the `TRASH` button each time the camera powers on, even when waking up from an automatic power off.
