## Initial Check After Building

After assembly, you can verify that everything is functioning correctly. On the first startup or after a new firmware installation, the EEPROM will reset to default values. This behavior depends on the programmer you use. For example, the Arduino IDE typically resets the EEPROM to default.

---

### How to Disable Test Mode

To disable Test Mode:
1. Set all DIP switches to **ON**.
2. Reset the board.
3. Set all DIP switches to **OFF**.
4. Reset the board again.

Test Mode will remain disabled until the next firmware upload.

---

### How to Identify if Test Mode is Active

If Test Mode is active:
- The LED will light **green**, then **red**, and then remain steady **green**.

---

### How Test Mode Works

1. Take a wire at least 10cm long.
2. Connect the wire to the last pin of the ZIF socket (on the upper-right side when the PCB text is oriented correctly for reading).
3. Ensure that **all DIP switches are in the OFF position**.

Now, use the wire to touch each contact on the ZIP and ZIF sockets:
- While touching a pin, the **red LED** should illuminate (creating a yellowish light with the green LED still on).
- **Exceptions:**
  - **Pin 15 of the ZIF** and **Pin 20 of the ZIP** (far-right pin): The LED will turn off.
  - **Pin 5 of the ZIP** is ground, so no LED change will occur.

For all other pins, the **red LED** should illuminate while the green LED remains on. If this does not happen, check your soldering.

---

### Disabling Test Mode

Refer to the instructions above to disable Test Mode.

---

### Video on Test Mode

For a demonstration of Test Mode, watch the [YouTube video](https://youtu.be/t8-MixAbiWc).
