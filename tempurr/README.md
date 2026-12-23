# TemPurr wearable

I built a wearable to distinguish rest from activity using optical pulse and skin temperature. The hardest part was figuring out when each pulse happened.

## The enclosure is part of the measurement

The MAX30102 looks for small changes in reflected light as blood volume changes. If the board rocks against the skin, the light path changes too. An air gap also makes it harder for the TMP117 to track skin temperature.

I designed the enclosure in SolidWorks to hold both sensors against the same surface. I soldered the electronics, integrated an Adafruit nRF52840 Feather and wrote the CircuitPython logger. The board sends infrared readings and temperature over Bluetooth Low Energy, with a battery level when available.

## One minute, one activity

When I sit down to record, I choose Resting. If I get up and start walking, I switch to Active. The timer starts over so the walk doesn’t get mixed in with the time I spent sitting.

After a full minute with a usable signal, TemPurr saves one row: the time, average skin temperature, pulse rate, variation between pulse intervals (RMSSD) and the label I chose.

## From sensor to screen

I built a local dashboard with Starlette, HTML, CSS and JavaScript. The Bluetooth receiver timestamps each packet as it arrives, so the screen can refresh once a second without missing the readings in between.

![TemPurr Signal lab showing synthetic pulse peaks](signal-lab.webp)

The peaks here alternate between 760 and 840 milliseconds apart. That averages 75 beats per minute, but consecutive intervals differ by 80 milliseconds. That’s what the RMSSD tile picks up.

I can drop two seconds from this test signal to check that the detector leaves the estimates blank. The lab never saves training data.

## Every active example came from one day

In Jupyter, I used pandas and scikit-learn to train a random forest. Each of its 100 decision trees learned rules from a different sample of labeled minutes, using skin temperature, pulse rate and the variation between pulse intervals (RMSSD).

The forest averages the trees’ estimates of how likely a minute is to carry the Active label. That score doesn’t measure fatigue or tell someone when it’s safe to keep working.

A random split could put neighboring minutes from one session in both training and testing. I checked whether we could test on whole days instead. Setting aside day two leaves no Active examples to learn from, so I couldn’t report a meaningful four-day score.

[All projects](../)
