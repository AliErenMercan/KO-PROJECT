# Contrastive Ensembles

Google Drive’da tüm notebook’ları ve iki ZIP dosyasını aynı klasöre koyun. İlk hücredeki `BASE_PATH` değerini bu klasörün yoluna ayarlayın. ZIP’leri açmanıza gerek yok.

```text
Project/
├── prepare_dataset.ipynb
├── baseline.ipynb
├── hpo.ipynb
├── train.ipynb
├── ensemble.ipynb
├── results.ipynb
├── tr-legal-triplets.zip
└── modernbert-tr-embed.zip
```

## tr-legal-triplets.zip

[Veri setinin cleaned klasöründeki](https://huggingface.co/datasets/yunus-emre/tr-legal-triplets/tree/main/data/cleaned) 21 Parquet dosyasını doğrudan ZIP’e ekleyin.

```text
tr-legal-triplets.zip
├── train-00000-of-00021.parquet
├── train-00001-of-00021.parquet
├── ...
└── train-00020-of-00021.parquet
```

## modernbert-tr-embed.zip

[Model dosyalarını](https://huggingface.co/ytu-ce-cosmos/modernbert-tr-embed/tree/main) içeren `modernbert-tr-embed` klasörünün kendisini sıkıştırın.

```text
modernbert-tr-embed.zip
└── modernbert-tr-embed/
    ├── config.json
    ├── config_sentence_transformers.json
    ├── model.safetensors
    ├── modules.json
    ├── sentence_bert_config.json
    ├── special_tokens_map.json
    ├── tokenizer.json
    ├── tokenizer_config.json
    └── 1_Pooling/
        └── config.json
```
