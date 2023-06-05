**下载了将近24G的文件到 C:\Users\sun78\.cache\huggingface 和 C:\Users\sun78\.cache\suno**


runfile('D:/software/17_git_bash/bark/20230605_test.py', wdir='D:/software/17_git_bash/bark')

C:\Users\sun78\anaconda3\lib\site-packages\torchaudio\backend\utils.py:74: UserWarning: No audio backend is available.
  warnings.warn("No audio backend is available.")

No GPU being used. Careful, inference might be very slow!

Downloading text_2.pt:   0%|          | 0.00/5.35G [00:00<?, ?B/s]

C:\Users\sun78\anaconda3\lib\site-packages\huggingface_hub\file_download.py:133: UserWarning: `huggingface_hub` cache-system uses symlinks by default to efficiently store duplicated files but your machine does not support them in C:\Users\sun78. Caching files will still work but in a degraded version that might require more space on your disk. This warning can be disabled by setting the `HF_HUB_DISABLE_SYMLINKS_WARNING` environment variable. For more details, see [here](https://huggingface.co/docs/huggingface_hub/how-to-cache#limitations).
To support symlinks on Windows, you either need to activate Developer Mode or to run Python as an administrator. In order to see activate developer mode, see this [article](https://docs.microsoft.com/en-us/windows/apps/get-started/enable-your-device-for-development).

  warnings.warn(message)

Downloading (...)solve/main/vocab.txt:   0%|          | 0.00/996k [00:00<?, ?B/s]

C:\Users\sun78\anaconda3\lib\site-packages\huggingface_hub\file_download.py:133: UserWarning: `huggingface_hub` cache-system uses symlinks by default to efficiently store duplicated files but your machine does not support them in C:\Users\sun78\.cache\huggingface\hub. Caching files will still work but in a degraded version that might require more space on your disk. This warning can be disabled by setting the `HF_HUB_DISABLE_SYMLINKS_WARNING` environment variable. For more details, see [here](https://huggingface.co/docs/huggingface_hub/how-to-cache#limitations).
To support symlinks on Windows, you either need to activate Developer Mode or to run Python as an administrator. In order to see activate developer mode, see this [article](https://docs.microsoft.com/en-us/windows/apps/get-started/enable-your-device-for-development).

  warnings.warn(message)

Downloading (...)okenizer_config.json:   0%|          | 0.00/29.0 [00:00<?, ?B/s]

Downloading (...)lve/main/config.json:   0%|          | 0.00/625 [00:00<?, ?B/s]

Downloading coarse_2.pt:   0%|          | 0.00/3.93G [00:00<?, ?B/s]

Downloading fine_2.pt:   0%|          | 0.00/3.74G [00:00<?, ?B/s]

Downloading: "https://dl.fbaipublicfiles.com/encodec/v0/encodec_24khz-d7cc33bc.th" to C:\Users\sun78/.cache\torch\hub\checkpoints\encodec_24khz-d7cc33bc.th
100%|██████████| 88.9M/88.9M [00:05<00:00, 16.4MB/s]

100%|██████████| 100/100 [01:34<00:00, 1.05it/s]

100%|██████████| 36/36 [08:11<00:00, 13.66s/it]


***

**第一次训练输出的内容**  

runfile('D:/software/17_git_bash/bark/20230605_test.py', wdir='D:/software/17_git_bash/bark')

Reloaded modules: bark.model, bark.model_fine, bark.generation, bark.api, bark

No GPU being used. Careful, inference might be very slow!

100%|██████████| 100/100 [01:03<00:00,  1.58it/s]

100%|██████████| 25/25 [05:30<00:00, 13.22s/it]