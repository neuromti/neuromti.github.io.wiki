# Loss of License

## Description

The name of the computer is always identical and does not change. And I agree with your IT department, this would not make any sense.

It is only within tyroS that different network settings cause it to perceive a different "computer number" (even with an unchanged "computer name"). Therefore it requires a different key. It feels to us that this is a bug in how tyroS manages the licensing.  Apparently the "computer number" is hashed from a specific hardware configuration, and the network connections should not be part of this.

## Solution

Hello Robert,

now I see the problem. It is the first time that I see this but we could try a little workaround here:

https://www.windowscentral.com/how-change-priority-order-network-adapters-windows-10

Give the Ethernet adapter the priority value 1. Normally this should help, and you can verify it by using ipconfig /all again and in both cases, connected or not, it should display the ethernet adapter on the first place. If this alone is not enough, also assign higher values (2,3,4,..) to the other adapters.

## Resolution 

Dear <NAME>

thanks for the advice. We were able to give the solution a try today.

After setting the Ethernat-Adapter to priority 1 and the WLAN-Adapter to priority 2:

With license key missing (so we were able to see the computer number), unplugging and replugging of the Ethernet cable did not change the computer number within tyros 5.1.
After entering the license key, unplugging and replugging did not reset the license and tyros 5.1 did not request the key again.

In both cases, deactivation/activation of the Ethernet-Adapter folowing unplugging/replugging was confirmed by reading the output of "ifconfig /all".

It seems the issue can been successfully controlled by setting the adapter priorities.

Thanks again!

All the best in 2020,

Robert and Nadya