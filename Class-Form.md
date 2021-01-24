# Class Form

## Constructor

**newForm**(x,y,w,h,title.s)

| Arguments | Description |
| --- | --- |
| X | Position of windows on X |
| Y | Position of windows on Y |
| w | Width of windows |
| h | height of windows |
| title.s | title of windows |
<br>

## Getters
<br>

| Methods | return value |
| --- | --- |
| getFlag() | instance of FormFlags 
| getSize() | instance of Sizes
| getPosition() | instance of Position
| getTitle.s() | title.s
| isMainForm() | flag main form
| getID() | Id of window (only if it open)

<br>

## Setters

| Methods | argument | returned value |
| --- | --- | --- |
| setTitle(titles,s) | title of window title | void | 
| setMainForm(state.b) | boolean (if is true the program will be close when the window was be closed) | void |
| setMainLayout(layout) | an object extended from Layout class
| setFlags(Flag) | see the documentation of purebasic for know the windows flag list|void|

<br>

## Public Methods

<br>

```
open(motherWindow = 0)

```
_Open the window_  
  

| argument | drescription | return value |
| --- | --- | --- |
| motherWindow| an window instance if the window is a daugther| id of window|  
  
 <br> 

```
close()

```
_Close the window_  
<br>
```
addCloseListener(listener)

```  

<br>

_Your callback method will call when the window will closed, if you return a true value the window don't be close_

<br>

| argument | drescription | return value |
| --- | --- | --- |
| listener| an listener instance | listener instance| 

<br>

```
addSizeListener(listener)

```

<br>

_Your callback method will call when the window will resized_

<br>

| argument | drescription | return value |
| --- | --- | --- |
| listener| an Listener instance | listener instance| 

<br>

```
setMenu(menu)

```

<br>

_Set the window menu._

<br>

| argument | drescription | return value |
| --- | --- | --- |
| menu| an Menu instance | Menu instance| 
