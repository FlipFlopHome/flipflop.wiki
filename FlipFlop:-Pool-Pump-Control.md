# Flip-Flop: Pool Pump Control #

Finally got around to install the Flip-Flop switch module to control my pool pump.  
For those of you who are not familiar with the module, [refer to this link.](https://github.com/FlipFlopHome/flipflop/wiki/FlipFlop-Switch-Module---Pinout)  

The Flip-Flop Switch Module is paired with an AC/DC power supply board. The power supply takes 120V-220V AC and deliver a 12V DC @ 250mA. The 12V is used to power the Relay and the Flip-Flop Switch Module. The Switch Module takes the 12V an regulates it to 3.3V.  

The AC/DC has an integrated relay that is used to switch electrical device on an off. The relay is controlled via a GPIO coming from the Switch Module.  
The Switch Module also has a push button (with integrated LED to show the current state of the relay) to directly control the relay state. The relay can also be controlled by sending a command over wifi to the Switch Module.  


![Flip-Flop Switch Module Img1](https://cloud.githubusercontent.com/assets/11689139/16156172/e34b0ae8-3480-11e6-93ec-8366f90118a4.jpeg)

![Flip-Flop Switch Module Img2](https://cloud.githubusercontent.com/assets/11689139/16156177/e371ce3a-3480-11e6-8973-4bae6aa354e3.jpeg)

![Flip-Flop Switch Module Img3](https://cloud.githubusercontent.com/assets/11689139/16156174/e34c81ac-3480-11e6-8c75-2568f6f0df2c.jpeg)

![Flip-Flop Switch Module Img4](https://cloud.githubusercontent.com/assets/11689139/16156175/e34cdf3a-3480-11e6-960c-03d76d78f996.jpeg)