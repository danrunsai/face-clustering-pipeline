# Local Face Clustering Pipeline

Cluster thousands of event photos by person, entirely on local hardware.

## Pipeline
1. Detect faces and compute embeddings for every photo
2. Cluster embeddings with a conservative similarity threshold
3. Human names a few dozen clusters instead of reviewing thousands of photos
4. Propagate names to every photo each person appears in
5. Duplicate detection across merged photo sets

## Results on a real set
- 3,272 photos processed locally
- 9,484 faces detected
- Full pass in under three minutes on local GPU hardware

## Why local
Family photos should not be uploaded to a cloud face service. Everything runs on my own hardware.
