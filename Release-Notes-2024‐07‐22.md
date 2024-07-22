New Features: 
- The Board (Game Map) can now be dragged with the right mouse button, both in flat and isometric mode. 
- The Board is now displayed "below" all the other sections of the interface.

- Stories have been added for component [DragScrollArea](https://qudlaty.github.io/BloodAndBullets/storybook-static/?path=/story/components-dragscrollarea--with-board), 
  - DragScrollArea has been refactored to:
    - better accommodate the rotated Board by auto-resizing the internal container div, also providing additional breathing space around content 
    - be ready to auto-scroll to center an element by a provided CSS Selector (not yet used)
