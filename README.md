# KI-NP review notebooks

The two notebooks run by the BirdNET review workflow on usegalaxy.eu:

- `birdnet_review_panel.ipynb`: the prepare step. It reads a park's detections from the parks store, picks what to review, and seeds the annotator.
- `birdnet_review_ingest.ipynb`: the scoring step. It scores what the reviewer handed back.

The workflow fetches them from this repository when a review runs, so reviewers never pick a notebook by hand. Keep the two from the same commit.

They are generated from the source repository by its `make review`, so do not edit them here.
