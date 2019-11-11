The Lynxes board has a number of modules that need 5v or use a stepped down 3.3v from 5v, as well as dedicated 5v power outputs and fan outputs. This means the Lynxes board needs a lot of Mini Bucks, but the good news is compared to a linear regulator you can't beat mini bucks when talking thermal dangers and power efficiency (important for battery drones).

Most Mini Buck manufacture/sellers sell these things by 5pcs, so you will need to order two of them, which should cost you less than 15$ and has a very low rate of DOA boards.

## Installing

The 5v MiniBuck power bank lives along side the main buck boost converter on the Lynxes board. To install them you will need 18 90deg pin headers (each MiniBuck takes 3 pins).

To start, you want to break the 90deg pins into groups of three and mount / solder them onto the mini buck so that the 90deg bend comes out the front of the MiniBuck, and the soldering happens on the back (back has pinout key, front has voltage adjuster).

Once you have all 6 MiniBuck's soldered up with 90deg pins, you next will need to configure their output voltage down to 5v from the factory default 11.85v. To do this, you will need a multi meter to test the ground and VO pins while you turn the voltage adjuster screw on the MiniBuck. DO NOT TRY AND SKIP THIS STEP BY SOLDERING THE 5V JUMPER ON THE BACK OF MINIBUCK, THIS WILL LEAVE YOU WITH 4.5V NOT A FULL 5V AND CAUSE ISSUES LATER ON!

Once you have physically limited each MiniBuck module to 5v output, you can mount them to the Lynxes board and solder them on. Please be mindful of the pinout of the MiniBuck and labels on the Lynxes board to ensure you install them correctly.

And that's it!
NOTE: NEVER EVER EVER INCREASE THE MINIBUCKS TO OVER 5V OR YOU WILL BURN MOUNTED COMPONENTS!