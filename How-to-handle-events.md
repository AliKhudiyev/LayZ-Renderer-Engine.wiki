# Event Handling

Events in the *LayZ* engine are very simplified by saving all the event logs in the *Window* class. So, you don't need to worry about events not being registered and in fact, the *Window* class itself registers and saves all of them such as keyboard, mouse and cursor events. All you need to do is to call **getEventData()** function to get the latest event log.

```
Window* win = new Window("Event Handling", 640, 480);

while (win->isRunning()) {
   auto eventData = win->getEventData();
   win->onUpdate();
}
```

## EventData

*EventData* class contains logs of several events(keyboard, mouse etc.). The structure is pretty simple:

```
struct EventData {
   int key, scancode, action, mods;
   double xpos, ypos;
   int button;
};
```

<table>
<thead>
   <th>Variable</th>
   <th>Meaning</th>
</thead>

<tbody>
   <tr>
      <td>key</td>
      <td>Key name(i.e. the key 'A' or 'Shift')</td>
   </tr>
   <tr>
      <td>scancode</td>
      <td>b</td>
   </tr>
   <tr>
      <td>action</td>
      <td>Action(i.e. pressed, released, repeated)</td>
   </tr>
   <tr>
      <td>mods</td>
      <td>b</td>
   </tr>
   <tr>
      <td>xpos</td>
      <td>x position of the cursor</td>
   </tr>
   <tr>
      <td>ypos</td>
      <td>y position of the cursor</td>
   </tr>
   <tr>
      <td>button</td>
      <td>Mouse button(i.e. left, middle, right mouse buttons)</td>
   </tr>
</tbody>
<\table>

```
if (eventData.key == LYZ_KEY_A && eventData.action == LYZ_KEY_PRESSED) {
   // do something
}
```

All preprocessor directives such as *LYZ_KEY_A* or *LYZ_KEY_PRESSED* can be found on [Preprocessor Directives wiki](https://github.com/AliKhudiyev/LayZ-Renderer-Engine/wiki/Preprocessor-directives).