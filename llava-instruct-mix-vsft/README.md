---
dataset_info:
  features:
  - name: messages
    list:
    - name: content
      list:
      - name: index
        dtype: int64
      - name: text
        dtype: string
      - name: type
        dtype: string
    - name: role
      dtype: string
  - name: images
    sequence: image
  splits:
  - name: train
    num_bytes: 9992582190.928007
    num_examples: 259155
  - name: test
    num_bytes: 525935525.39699405
    num_examples: 13640
  download_size: 11407075653
  dataset_size: 10518517716.325
configs:
- config_name: default
  data_files:
  - split: train
    path: data/train-*
  - split: test
    path: data/test-*
---

[theblackcat102/llava-instruct-mix](https://huggingface.co/datasets/theblackcat102/llava-instruct-mix) reformated for VSFT with TRL's SFT Trainer.

See https://github.com/huggingface/trl/blob/main/examples/scripts/vsft_llava.py. 



