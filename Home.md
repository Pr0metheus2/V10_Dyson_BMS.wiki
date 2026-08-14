## Welcome to the Unofficial Dyson V10 Battery Management System firmware page!

The purpose of this project is to produce replacement firmware for the Battery Management System (BMS) in Dyson V10 series vacuum cleaner battery packs - shown below.

![v10-closeup](https://github.com/davidmpye/V10_Dyson_BMS/assets/2261985/9c3c997c-1c46-4f77-aa3a-e4a8f9b940f4)

It's needed because the original, 'stock' firmware will permanently disable the pack if certain cell faults occur (such as out-of-balance >300mV).  Even replacing the cells will not allow the pack to work again, confining it permanently to eWaste.  This is **not cool**.

In addition, the stock firmware requires serial communication with a Dyson vacuum cleaner - if no cleaner is connected, the pack will not start.  This firmware removes that requirement, so you can use the pack to supply power to another device you own if you like.

This firmware allows you to unlock the pack again, rebalance it, replace the cells, use it for a different purpose, even!  Whatever you want.

You don't even have to open the battery case! [More information](https://github.com/Pr0metheus2/V10_Dyson_BMS/wiki/Flashing)

**Take control of your packs! You can even reprogram the battery with just a Raspberry Pi using an automated process - see [[HERE | https://github.com/Pr0metheus2/V10_Dyson_BMS/wiki/Flashing#flashing-with-a-raspberry-pi-as-the-programmer]]**

![v10small](https://github.com/davidmpye/V10_Dyson_BMS/assets/2261985/1e88cf50-33de-437f-a9fb-07bd52d1e4b9)
