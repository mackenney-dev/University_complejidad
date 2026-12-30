# Sorting Algorithm Lab

A desktop app that runs Bubble, Insertion, Quick and Heap Sort on the same kind of data and compares the measurements with theory. University project; the app and the report are in Spanish.

![Running time of the four algorithms by input size](pictures/sorting-lab.png)

## What it does

- Runs all four algorithms on a series of sizes, such as `1k, 5k, 10k`, with repetitions.
- Uses random, sorted, reversed or nearly sorted data.
- Measures time and counts instructions.
- Draws both against the input size, with an optional logarithmic scale and standard deviation.
- Exports the averages to CSV.

## Run it

Needs Python 3 with Tkinter. No other packages.

```bash
python CDA_tarea.py
```

## Theory

| Algorithm | Best | Average | Worst | Extra space |
|---|---|---|---|---|
| Bubble Sort | O(n) with early exit | O(n²) | O(n²) | O(1) |
| Insertion Sort | O(n) | O(n²) | O(n²) | O(1) |
| Quick Sort | O(n log n) | O(n log n) | O(n²) | O(log n) |
| Heap Sort | O(n log n) | O(n log n) | O(n log n) | O(1) |

This Bubble Sort has no early exit, so it takes O(n²) steps even on sorted data.

The full analysis is in `Informe_Algoritmos_Ordenamiento.docx`.

## License

MIT
