# RGB Compability
Staff Facilities is compatible with the new RGB format of 1.16+ minecraft versions! You can actually use two different methods:

### Regular Method
This regular method is one implemented by the spigot API, in which you can use this format to make RGB colors: **&x&f&f&7&f&5&0** (coral). Basicly, what you need to do, is first put **&x** to let the plugin know an RGB color is commming, and then each hex number followed by an **&**. [See the color](https://www.color-hex.com/color/ff7f50)

### Hex Format Method
This is another method implemented by StaffFacilities. For performance measures, this method is disabled by default and you need to manually enable it in the config.yml file. For enabling, go to the config file and in the Enable section set **RGBHexFormat** to true (close to line 53)

After that, all messages sent by the plugin will also recognize this format for RGB support: **#ff0000** (true red). Basicly, you need to put a **#** followed by the 6 hex numbers. [See the color](https://www.color-hex.com/color/ff0000)

### Example of both methods:
message: "**&2**Hey this is green! **&x&f&f&7&f&5&0**Here is the regular method with coral! **#ff0000**Here is the HEX format method with true red **&b**!"

![See an image of that message!](https://i.imgur.com/Dv8cOBn.jpg)