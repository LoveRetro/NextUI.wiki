Since TrimUI devices come with many LEDs, it is cool to play with them.

> [!NOTE]
> For now, NextUI mainly focuses on TrimUI Brick, which has two LEDs for function keys(marked as FN1 and FN2), a pair of LED for L&R triggers(marked as L1, L2, R1, R2), a top atmosphere light and a light power button. NextUI will enable players to change these LEDs' color. For TrimUI Smart Pro, a dedicated LED control app will be available in the future(since it has different LEDs).

> [!IMPORTANT]
> As the LEDs of TrimUI devices are not good enough for so many colors, please NEVER expect them display accurately. Sometimes the red is displayed like orange, sometimes the blue looks like mint or cyan. That's right, and it's charming, isn't it? It's also not a good idea changing power button's LED, as it is used as information for battery indicator. For now(NextUI 2.4.0), the power button's LED keeps red when charging and never turns to green even the battery is full. Please wait for future updates for that.

# LED Control App
On home screen, select `Tools`, then select `LedControl`.

The settings of LEDs is mainly 6 options:

## `LED` Selection
Select which LED to be set. Options are:
* F1
* F2
* Top Bar
* L&R Triggers

You can iterate these LEDs with pressing L&R triggers.

## `Effect`
The blink effect of LEDs. Options are:
| Effect Name  | Description |
| ------------- | ------------- |
| Static  | Keep the LED(s) on and never blink.  |
| Blink 1  | Quickly blink 1 time.  |
| Blink 2  | Quickly blink 2 times.  |
| Linear  | Slowly increase the brightness and then fall back to off.  |
| Breathe  | Slowly increase the brightness and slowly decrease the brightness(pulse).  |
| Interval Breathe  | Slowly increase the brightness and slowly decrease the brightness, giving a little pause between pulses.  |

## `Color`
The color of LED(s). There are many options, just pick up your favorite!

## `Speed`
The speed of each time pulse in millisecond(ms).

## `Brightness`
The brightness of LED(s). Set to _0_ if you want to totally light off selected LED(s).

## `Info brightness`
The brightness of LED(s) when some information comes, like low power reminder, or the device will turn off. Set to _0_ if you want to totally light off selected LED(s).

# Ambient Mode
NextUI introduces ambient lights for in-game experience. It makes your LEDs change color smoothly with the content of your screen(like  ambient backlighting for TV).

To turn ambient mode on, just in game, press `Menu` button, select `Options`, then select `Frontend`. You will see `Ambient mode`(default: _off_). You can select which LED(s) to use for ambient mode, or you can make all LEDs use ambient mode by selecting _All_.

The brightness of ambient mode is set to **maximum** because we find it only work correctly when LEDs are set to full brightness. The LED controllers is a little crappy and sometimes anything lower than 80% or so, it happens to give wrong color. Maybe the future stock firmware from TrimUI will fix that, who knows!