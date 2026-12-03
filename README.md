# Team 10 (Brute Force): Assignments 3 + 4, The Doorbell That Reads Your Hand

Shreyas · Prajwal A U · Niranth Suraj Parashar · Shamith N
Board: ESP32-S3-DevKitC-1 N16R8 · Arduino core esp32 3.x · ESP32S3 Dev Module, USB CDC On Boot Enabled, OPI PSRAM

| file | what |
|---|---|
| `doorbell_gesture.ipynb` | the notebook with all outputs (`TEAM = 10`, four TODOs filled in) |
| `model_float.npz`, `model_ptq8.npz`, `model_ptq2.npz`, `model_qat2.npz` | the four models we put on the board |
| `results_float.json` … `results_qat2.json` | everything `run_on_board.py` measured for each model |
| `doorbell_gesture/` | the sketch exactly as uploaded (unchanged `.ino` and `mlp.h`; `model.h` is the last one we uploaded, `qat2`; the others are made with `python export_model.py model_<name>.npz`) |
| `board_link.py` | **changed by us**: `_send()` writes frames in 128-byte chunks, because the S3's native USB CDC has a 256-byte receive buffer and dropped our 1,213-byte frames |
| `plots/` | gesture, PTQ vs QAT, placement and verdict plots |
| `team_10_report.pdf` | the report |

## Results

| model | board accuracy | fastest | where |
|---|---|---|---|
| float | 0.942 | 2241.6 µs | SRAM + c |
| **ptq8** | **0.942** | **637.3 µs** | **SRAM + simd** |
| ptq2 | 0.350 | 637.2 µs | SRAM + simd |
| qat2 | 0.892 | 637.3 µs | SRAM + simd |

Kernel `c` on the board gives the same answer as our NumPy `int_forward` on 120/120 windows for all four models.
