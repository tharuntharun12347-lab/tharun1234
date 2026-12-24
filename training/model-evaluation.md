# Held-out YOLO evaluation

Held-out test split. Input size: 512px.
Overall mAP@50: 0.768; mAP@50-95: 0.385.

| Class | Precision | Recall | mAP@50 | mAP@50-95 |
|---|---:|---:|---:|---:|
| motorcycle | 0.834 | 0.937 | 0.942 | 0.636 |
| helmet_on | 0.558 | 0.689 | 0.683 | 0.289 |
| no_helmet | 0.795 | 0.627 | 0.739 | 0.320 |
| rider | 0.595 | 0.654 | 0.591 | 0.215 |
| triple_riding | 0.809 | 0.842 | 0.883 | 0.463 |

## Browser alert cutoff

The website requires a 0.35 confidence score for a triple-riding box to suppress weak, oversized false alarms. Evaluated at this fixed confidence on the held-out test split, triple-riding precision was 0.848 and recall was 0.737. At 0.50 confidence, precision rose to 0.867 while recall fell to 0.342; at 0.60, precision was 1.000 and recall 0.211. The website uses 0.35 as a practical balance, not as a guarantee. A missing alert does not rule out triple riding.
