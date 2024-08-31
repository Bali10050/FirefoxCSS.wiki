For some UI elements you might not want to see, I added some `/*  commented out  */` code. You just need to uncomment the corresponding lines of css to remove these UI elements. You can do this by removing the `/*` from the beggining of the line. These lines are in the beginning of the css, and here you can find the line number, and what to look for.

![Image](https://github.com/user-attachments/assets/cdb0bf81-7eeb-4155-a133-48deba166596)


### Reload/stop button on `line 4`

```
/*  #reload-button, #stop-button{display:none !important}  /*  Removes the reload/stop button  */
```

***

### Forward/back button on `line 6`
```
/*  #back-button, #forward-button{display: none !important}  /*  Removes the forward/back button  */
```

***

### Close tab on `line 8`
```
/*  .tab-close-button{display: none !important}  /*  Removes the x-button from the tabs  */
```

***

### Newtab button on `line 10`

```
/*  #tabs-newtab-button, #new-tab-button{opacity: 0 !important}  /*  Hide newtab button  */
```
