**Q. Do I need to purchase an additional antenna with the LightGateway Plus?**

A. Yes, you should purchase an outdoor antenna. While the LightGateway Plus comes with a basic 433 MHz rubber duck antenna (2 dBi gain), this included antenna is:

* Designed for indoor use only

* Low-gain and low-cost

* Not suitable for the device's intended outdoor operation

Since the LightGateway Plus is solar-powered and meant to be installed outdoors, an external outdoor-rated antenna is required for proper operation.

**Q. Is LightGateway Plus compatible with 0.96-inch OLED displays?**

A. Yes, LightGateway Plus supports 0.96-inch OLED displays. When purchasing a display separately, ensure it meets these requirements:

* I2C interface
* Correct pinout sequence: VCC, GND, SCL, SDA
* Operating voltage compatible with the module's specifications

![light_gateway_plus_v_1_0_with_display](https://github.com/user-attachments/assets/ae0f1b02-cb9f-4dd8-b233-e89f364c1663)

**Q. Can you share dimensioning for the mounting holes?**

![light_gateway_plus_v_1_0_dimensions](https://github.com/user-attachments/assets/8782ebe8-5fe8-4bb5-87b1-efe92e5c4957)

**Q. Do I need to install firmware to use LightGateway Plus for LoRa APRS?**

A. No, no firmware installation is required. The LightGateway Plus comes with:

* Pre-installed LoRaAPRS software
* Ready for immediate use after configuration
* Configuration can be done through the web interface

For detailed setup instructions and configuration options, you can visit the LightLoRaAPRS repository at https://github.com/lightaprs/LightLoRaAPRS.

**Q. Can I use LightGateway Plus as a Tracker?**

A. No, you cant. I does not have a built-in GPS module, but if you attach an external GPS module it's possible.

**Q. Can I use any solar panel ?**

A. LightGateway Plus support any solar panel between 5 Volt and 28 Volt but we suggest at least 25 Watt solar panels, especially for winter season.

![light_gateway_plus_v_1_0_ym3kcn_4_setup1](https://github.com/user-attachments/assets/2c4244fa-c5bc-4e4e-9143-d78eae4e2f66)

**Q. What about batteries, any suggestions ?**

A. We suggest 2600 mAh 1S Li-Ion batteries. But never install used old laptop batteries. They don't perform well especially in cold environments.

![light_gateway_plus_v_1_0_batteries](https://github.com/user-attachments/assets/4777d09c-b1af-460f-b7a5-92bfe726a5c9)

**Q. Can I use this module in harsh environments ?**

A. Absolutely but with proper batteries. We setup 3 digipeaters on top of 3 different mountains (900 meters/3.000 feet and 1.500 meters/5.000 feet) and they are still operational for a year.

**YM3KCN-4** : https://aprs.fi/#!z=9&call=a%2FYM3KCN-4&timerange=3600&tail=3600

<img width="477" alt="image" src="https://github.com/user-attachments/assets/ce393576-fc25-45c4-9aa7-c98fc2b317e9" />

![light_gateway_plus_v_1_0_ym3kcn_4_setup2](https://github.com/user-attachments/assets/c26a3adf-e835-4b91-ad27-5ff44dea2d30)

**TA3F-1** : https://aprs.fi/#!z=13&call=a%2FTA3F-1&timerange=3600&tail=3600

<img width="458" alt="image" src="https://github.com/user-attachments/assets/c22a4a1d-bcd3-47ae-84f4-708b0efd92c9" />

![light_gateway_plus_v_1_0_ta3f_1_setup1](https://github.com/user-attachments/assets/e520ee88-0757-4468-8b2e-732552db7605)

![light_gateway_plus_v_1_0_ym3kcn_4_setup2](https://github.com/user-attachments/assets/e34be2a2-216e-44e4-8f0c-c1f78a6140af)

**Q. What is the coldest temperature can LightGateway Plus can operate ?**

A. So far we measured -11C (12F) with on board temperature sensor.

<img width="667" alt="YM3VKV-16-coldest" src="https://github.com/user-attachments/assets/247178be-1db9-49d5-88a2-466f2634db91" />

**Q. How does the system handle periods of limited sunlight, such as long winter nights or heavily cloudy days?**

A. During periods of insufficient sunlight when the solar panels cannot generate enough power to charge the batteries, the module automatically enters a deep sleep mode. This protective feature prevents battery damage that could occur from excessive discharge during low-power conditions. But this option only applicable for Digipeater mode.

<img width="409" alt="image" src="https://github.com/user-attachments/assets/c61af95a-4105-428f-9217-2d8c889bf46b" />
