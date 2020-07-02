# Custom hex colors with chatex - REQUIRES 1.16+
### Config
You can add custom colors in your config. The format is `key: value`, just like this:
```Yaml
#config.yml
colors:
  $g: '#00ff00'
                       #Your key is not restricted to any format!
  blueColor: '#0000ff' #This is also valid.
```
You than can use your custom color keys in the chat.The message `$g It's green` will result with the example-config in a green text "It's green" and `blueColor I'm blue` will result in a blue text saying "I'm blue."

### Warning for the "&" symbol and others.
If you have keys with special symbols quote them (e.g: &g -> "&g") to use them in game they will be not quoted.
So if you have ```"&g": '#00ff00'``` in your config in game you can use `&g`!

### Direct use
You can also write your colors directly in the messages e.g: `&#00ff00 This is Green &#ff0000 This is Red`, the format for this is `&#xxxxxx` (x represents any hex value).