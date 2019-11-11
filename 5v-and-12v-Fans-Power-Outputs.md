The Lynxes board has provided both 5v and 12v fan outputs.
These fan outputs can act as simple power outputs, but if used will not have any relay switch abilities like the 5v and 12v power relay outputs.

Because most non-rgb lit 5v fans come with only two pins, these 5v outputs do as well. However most 12v fans come with three pins, and the third pin is used to monitor fan RPMs. There is no PWM on these outputs so fan speed control is 1 setting of max speed.

12v fan power outputs do not have current limit, while 5v outputs have a 1A current limit per channel. Do not exceed 1a on either 5v power outputs or you risk creating a magic show of smoke and crispy MiniBuck boots.