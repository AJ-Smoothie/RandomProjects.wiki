Just in case anyone would like to do this, here are some instructions! I wanted to be able use the dial on the front of the GS20(X) to control the frequency, but I was in PLC mode. The GS20(X) runs in either one of two modes: **PLC Control Mode**, or **Drive Control Mode** which I'm going refer to as **PCM** & **DCM**. Just because the manual uses confusing language doesn't mean I have to! When in DCM, the drive controls the frequency, drive enable, accel etc. The Master Frequency Command Source (**MFCS**)  parameter (P00.2) when set to VR (7) enables the use of the VR to control the frequency.

Our life gets much harder when we switch to PCM. When in PCM mode, and we use any of the following commands such as FREQ, M1040 (drive enable) M1025 (run/stop), this disables any control DCM had over the AC drive. This means parameters such as the **MFCS** have no effect, and we are no longer able to use our VR to control the frequency. I call BS! My machine is still in its testing phase and I don't want hook up an external pot when there's a perfectly good one sitting on the drive's top cover. So how can we use it?

Well the manual is of no help of course, but I had a suspicion that the output of the VR must be stored somewhere, and huzza, it's stored in special register **D1035!** The output value is anywhere from 0-100%, which if you're familiar with the GS20's datatypes, will be anywhere from K0-K10,000. (*Remember all register values have two implied decimal places*).

We need to convert this 0-10,000 number to 0-6000 (0-60Hz). The easiest way to do that is to divide our output 10,000 by 1.6 (10,000 / 6,000 = 1.6), however decimal values prefixed with K can only be whole numbers. The easiest way to fix this problem is to multiply both our values by a factor of 10. This changes our equation to 100,000 / 16 = 6250 (which is close enough to 6000). We have to be careful though, because K maxes out at 32,767, unless we explicitly make it a **DOUBLE**. We also need to remember that a **double uses up four registers**. If we set D20 = 100,000, D20-D23 will be used for that value, and we will not be able to manipulate D1-23.

If this sounds complicated, don't worry, it's super easy in the program. We'll start by multiplying our VR register by 10. We need to make sure we use **DMUL** instead of MUL so that the system knows we need to use a DOUBLE, which is big enough to fit our number of > 32K. Our rung input will just be a normally closed M1 bit. That input instruction looks like this: <DMUL D1035 K10 D20>. The quotient will go into D20-D23, so don't try to use them for anything else.

![rung1](https://github.com/AJ-Smoothie/RandomProjects/assets/4484755/506c0477-81a1-4cfc-89ec-73ded025a9ed)


The next step is to divide the quotient (in D20) by 16. I'm assigning it to D24. That value should take up registers D24-27. The instruction is: <DDIV D20 K16 D24>.

![Rung2](https://github.com/AJ-Smoothie/RandomProjects/assets/4484755/7e707bd1-d9cd-4152-9406-75db90a5c8b6)

Now I want this value to be stored in retentive memory. I could have stored it in D0 right off the bat, but the problem is our result would take up 4 of my precious D0-D9 retentive registers. So I use a little trickery here: The double goes into 24 (..5, 6, 7), and then I simply copy the value of that register into my D0 retentive register. As long as the number we are copying (6250) is < 32k, it will only use one register to store it! That would be: <MOV D24 D0>

![Rung3](https://github.com/AJ-Smoothie/RandomProjects/assets/4484755/1d3b0845-65a5-4bd0-a24a-d54e6a19877e)

Then all we need to do is set our frequency, using D0 as the target value! <FREQ D0 D1 D2>

![Rung4](https://github.com/AJ-Smoothie/RandomProjects/assets/4484755/5109e018-2699-474f-ac10-b3a6fcb02d82)

I believe the saying goes, "battabeem, battaboom?"

You can download the file right here on my github.