# Frames tab

The Frames tab shows the sites a job will study, its [frame](Frames), without reading the Parquet files by hand.

![The Frames tab for luxembourg-bakeries: 30 rows, done, a list of bakery websites with the label ISO3166-1=LU, and a label count table with one label and 30 sites](images/app-frames.png)

Pick a job and press **Load**. The app reads the frame once in the background and shows:

- **Rows** and **State**: how many sites the frame holds and whether it is done.
- **First 200 rows**: host and label of the first 200 sites, in frame order.
- **Top 50 labels**: the most common labels with their counts. The app stops counting new labels after 10,000 distinct ones and says "and more", so a frame with a label per site does not fill your memory.

A frame that is still being built shows the rows written so far.
