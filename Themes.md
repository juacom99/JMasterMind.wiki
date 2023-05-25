# Themes Creation

1) Go to your game folder and create the folder themes if not exists

2) Inside themes folder create a folder with your theme's name

3) Inisde your theme folder you will need this files

| File  | Description  | Format     | Size |
|-------|--------------|------------|------|
|  theme.jmmt    | The themes metadata  | json | ----|
|  token.png     | The token image      | png| 38x38 px|
|  tokenMark.png | Is identical to token.png but with the trasnparent part of the image on whit and the opaques part in black  | png |38x38 px|
|selected.png| Image shown when a color is selected on the new Game dialog|png|38x38 px|
| result.png | The image to show on the guess result | png | 19x19 px|
|won.png| Image shown when a player win|png|250x312 px|
|lost.png|Image shown when a player loos|png|250x312 px|
|check.png| Image for the check button when on rest state|png|38x38 px| 
|check_r_a.png| Image for the check button when on active state|png|38x38 px| 
|addColor.png| Image for the add color button|png|19x19 px| 
|addColor.png|Image for the add color button when pressed|png|19x19 px|   

## theme.jmmt 

This file mas have the following properties
| Name  | Description  |
|-------|--------------|
|name   | The theme name|
| author| The name of the theme's author|
|backgroundColor| The background color for the windows|
|foregroundColor| The Color for the text|
|defaultTokenColor| the background color of the tokens when they have no color asigned|
|menuBackgroundColor| The background color for the top menu |

An example of a theme.jmmt
```{
  "name": "My Theme",
  "author": "My Name",
  "backgroundColor": {
    "r":43,
    "g":43,
    "b":43
  },
  "defaultTokenColor": {
     "r":111,
     "g":111,
     "b":111
  },
  "foregroundColor": {
    "r":225,
    "g":225,
    "b":225
  },
  "menuBackgroundColor":{
    "r":51,
    "g":51,
    "b":51
    }
}
```
Note that all the colors are object with the r (red), g (green), b (blue) propeties, this numbers must be between 0 and 255 

## Share you theme
Once you are done you can zip your theme's folder and send it to other players so they can use it to

## Add new Theme
on the configuration dialog on the bottom right of the themes list you  see a plus icon, click on it, select the zip file and pres open

