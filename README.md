# ASCII Animations Gallery

Animations created entirely out of text.

[View the gallery](http://ascii-art.pywebio.online/)

## Playing the animations

Open the gallery in a browser with JavaScript enabled. Python loops over
each animation's `frames` and sends one block of text at a time to the
PyWebIO client, which replaces the previous frame in the same spot.
The delay between frames is the animation's `duration` in milliseconds
(100 ms by default).

To run the gallery locally, run these commands from the repository root:

```sh
python -m pip install -r requirements.txt
python main.py
```

Open [http://127.0.0.1:8080](http://127.0.0.1:8080) and select an animation.

Learn more about [ASCII Animations](https://www.incredibleart.org/links/ascii.html)






