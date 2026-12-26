# Neptune 4 Pro pen plotter

Turn an Elegoo Neptune 4 Pro into a pen plotter with one 3D print. Nothing to buy, no firmware or config changes, and the original print head stays in place.

[العربية](README.ar.md)

The holder is also [on Printables](https://www.printables.com/model/1977063-neptune-4-pro-pen-plotter-keeps-3d-printing-no-fir).

![An eye drawn by the printer](examples/eye-drawn.jpg)

*Drawn by a Neptune 4 Pro, then cut along the frame.*

![The holder on the printer head, with a pen](images/holder-on-head.png)

- The holder uses the **two screws that already hold the front cover** of the head.
- The pen drops onto the paper **by its own weight**, so any pen sets its own height.
- The file homes the printer and waits twice: once while you fit the pen, once while you tape the paper. It continues when you set the print speed to 100% on the printer's screen.
- [`pen-plotter.html`](pen-plotter.html) turns a black and white picture or an SVG into G-code. It runs in your browser, offline.

Tested on one Neptune 4 Pro with the stock Elegoo configuration V1.6. Other Neptune 4 models are untested.

## Files

| File | What it is |
|---|---|
| [`holder/pen-holder.stl`](holder/pen-holder.stl) | Holder and clamp screw, ready to slice |
| [`holder/pen-holder.3mf`](holder/pen-holder.3mf) | The same parts, with walls and infill saved for some slicers |
| [`gcode/pen-test.gcode`](gcode/pen-test.gcode) | First drawing: square, circle and cross |
| [`gcode/pen-lift-test.gcode`](gcode/pen-lift-test.gcode) | Eight numbered lines, for removing small ticks at line ends |
| [`gcode/pen-level-test.gcode`](gcode/pen-level-test.gcode) | Lines over a whole A5 sheet, to check that the pen touches evenly |
| [`pen-plotter.html`](pen-plotter.html) | Picture or SVG to G-code |
| [`examples/eye.gcode`](examples/eye.gcode) | The eye drawing shown above |

## 1. Print the holder

![Parts on the print plate](images/print-plate.png)

PLA, 0.2 mm layers, 4 walls, 40% infill, **no supports**. Keep the parts the way they lie in the file.

It takes pens about 7 to 14 mm thick. A normal-length pen (about 14 cm) works best.

The two parts are the holder and its **clamp screw**:

<img src="images/holder.png" alt="The pen holder" width="420"> <img src="images/clamp-screw.png" alt="The clamp screw" width="300">

## 2. Fit the holder

![How the holder, the screws and the pen go together](images/how-it-fits.png)

1. Turn the printer off and let the head cool down.
2. Remove the two front cover screws, one on each side of the head (2.0 mm hex key). Hold the cover so it doesn't fall.
3. Put the holder over the cover. The **round hole goes on the left** and the **slot on the right**. Put the same two screws back. Each one should turn several full turns before it gets tight. If not, stop: the screw isn't holding.
4. Push the head by hand all the way left and right. Nothing may touch the frame.
5. Turn the clamp screw into the front by hand only.

The slot fits screws that are about 59 to 63 mm apart.

## 3. Draw

> **Take the pen out before you start any file, home the printer or print normally.** The head goes down to the bed when it homes. With a pen fitted, it would push the pen into the bed.

For the very first run, do everything without a pen, to see how the printer moves.

1. **Take the pen out**, clear the bed, and start `pen-test.gcode`.
2. The printer homes, rises 10 mm, moves above the front left corner of the paper area, lowers the nozzle to 5 mm, beeps and waits there.
3. Put a **scrap of paper** under the holder. Put the pen in, let it drop onto the scrap **by its own weight**, and tighten the clamp screw. Don't push the pen down.
4. **Check the height:** pull the scrap out slowly. If the pen leaves a line on it, the height is right. If not, loosen the screw, let the pen drop again and repeat.
5. Take the scrap away. On the printer's screen, set the **print speed to 100%**. If it already shows 100%, set it to 50% and then back to 100%. The pen lifts. Wait for **two beeps**.
6. Now put the **real paper** in, of the same thickness as the scrap. Put its front left corner under the pen tip, keep it straight, and fix all four corners with clear tape. The pen is in the air, so it leaves no blot. The test needs at least 10 × 10 cm.
7. Take your hands away and set the **print speed to 100%** again, the same way. After a few seconds the drawing starts.
8. When it finishes, **take the pen out**.

**Don't use Pause or Resume** on the screen. The stock Pause moves the head away from the paper. To stop, cancel the file and take the pen out before doing anything else.

Each wait lasts about an hour. After that **the printer carries on by itself**, so don't leave it waiting with a pen fitted.

![The test drawing](images/test-drawing.png)

### The pen follows the bed

No bed is perfectly flat. The file loads the **bed map your printer saved when it was levelled** and reads it under the pen tip, not under the nozzle. The head then rises and falls with the bed, so the pen touches lightly everywhere and doesn't need to be pushed down.

- Level the bed from the printer's screen first, and again whenever you change something on the bed.
- The files use the map named `11`, the one a stock Neptune 4 Pro loaded for normal prints. If the printer says `Unknown profile`, choose `6` or no map under **خريطة الصينية** in the tool.
- Before a long drawing, run `pen-level-test.gcode` on plain A5 paper turned sideways (about 1 minute). It draws lines over the whole sheet. They should look the same in the corners and in the middle.

## 4. Draw your own picture

Download `pen-plotter.html` and open it in a browser. Its text is in Arabic, so here is what each part does:

| On the page | Meaning |
|---|---|
| 1. الرسمة | Choose a picture (PNG, JPG, WebP, BMP) or an SVG |
| طريقة الرسم | Lines, with black areas filled in, or only the outline of the black |
| حدّ الأسود | How faint a line may be. Raise it if faint lines are missing, lower it if there are too many lines |
| دوّر الصورة | Turn the picture by 90 degrees. Useful for tall pictures on paper turned sideways |
| اعكس الألوان | Invert, for white lines on black |
| ارسم كادر أول شي | Draw a frame first, the size of the picture, to cut the paper along |
| 2. الورقة | Paper width, height, distance from the left and front of the bed, empty margin |
| اقلب الورقة بالعرض | Turn the paper sideways |
| بنص الصينية | Put the paper in the middle of the bed. This is also the default |
| سماكة خط القلم | Width of the line your pen draws, in mm. It decides how much fine detail is kept and how black areas are filled |
| 3. القلم | Pen position to the right and in front of the nozzle, pen pressure, bed map (خريطة الصينية), lift height, tick correction at line end and line start, speed |
| نزّل ملف G-code | Save the G-code |

### Cut the paper to the size of the picture

1. In the tool, tick **ارسم كادر أول شي على حجم الصورة** (draw a frame first).
2. The printer draws a frame around the picture before anything else, exactly the size of the picture.
3. Watch the frame while it is drawn. If the pen goes off the paper, cancel, take the pen out and move the paper.
4. When the drawing is finished, take the pen out, remove the tape and **cut the paper along the frame**.

This way the paper can be bigger than the picture and doesn't need to be cut first.

### Example: from picture to paper

| 1. The picture | 2. The lines in the G-code | 3. The result on paper |
|---|---|---|
| ![The original picture](examples/eye-original.jpg) | ![Lines in the G-code](examples/eye-plan.png) | ![The drawing on paper](examples/eye-drawn.jpg) |

The file is [`examples/eye.gcode`](examples/eye.gcode). It draws the frame first, 19 × 12.7 cm, and takes an estimated 25 minutes. Use A5 paper turned sideways, with its front left corner 12.5 mm from the left and 42 mm from the front of the bed (the middle of the drawing is then in the middle of the bed), and a thin pen (about 0.3 mm). The lines in this file were made with an earlier version of the tool.

### Tips

- Black becomes lines and white stays empty. Line drawings and colouring pages work best. Photos don't work directly.
- Areas wider than the pen line are filled with rings. Large black areas take a lot of time and ink, so choose the outline for those.
- Small details, such as faces in a group picture, need size. If they look unclear in the preview, use a larger sheet, a smaller margin or a thinner pen, and enter the pen's line width.
- A detailed picture takes a few seconds to convert and can take an hour or more to draw.
- The largest standard paper is A5. A4 doesn't fit, because the pen is about 50 mm in front of the nozzle.
- With the holder fitted, measure how far the pen tip is in front of the nozzle, and enter it in the second box under "3. القلم" (50 by default).

## Problems

| What you see | What to do |
|---|---|
| Small ticks at the ends of lines | Draw `pen-lift-test.gcode`, find the cleanest line, and enter its numbers from the table below |
| The line fades in some places | Level the bed again from the screen. If it stays, raise the pen pressure (ضغط القلم) from 0.2 to 0.4 |
| The pen presses hard in some places | Level the bed again, and let the pen drop by its own weight before you tighten it |
| `Unknown profile` | The printer has no bed map with that name. Level the bed, or choose another map in the tool |
| Long faint lines between shapes | The pen is slipping down. Tighten the clamp screw |
| `Must home axis first` | Take the pen out, home from the screen, and start again |

![The numbered lift test](images/lift-test.png)

When the pen lifts, the holder springs back a little and the tip slides. The file moves the head the other way to cancel this. The default is line 6.

| Line | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
|---|---|---|---|---|---|---|---|---|
| End of line (زحطة آخر الخط) | 0 | 0.4 | 0.6 | 0.8 | 1.0 | **1.2** | 1.4 | 0 |
| Start of line (زحطة أول الخط) | 0 | 0.2 | 0.4 | -0.2 | -0.4 | **0.6** | 0.8 | 0 |
| Pen pressure (ضغط القلم) | 0.2 | 0.2 | 0.2 | 0.2 | 0.2 | **0.2** | 0.2 | 0.1 |

## How the waiting works

The stock Pause and Resume move the head and the filament, which doesn't suit a cold pen plotter. Instead, the file sets the speed to 0.1% (`M220 S0.1`) and makes tiny 0.002 mm moves on the spot. They are smaller than one motor step, so the head looks still. Setting the speed back to 100% lets the file run on.

## Good to know

- The holder is plastic and bends a little. Draw at 30 mm/s and don't press hard.
- Use this at your own risk, and stay near the printer while it draws.
- Made with the help of Claude.

## License

[MIT](LICENSE)
