This report investigates the application of
Parameter-Efficient Fine-Tuning (PEFT) for the binary
classification of electrocardiogram (ECG) signals. Three
pre-trained foundation models—the general-purpose audio
models Wav2Vec2 and HuBERT, and the domain-specific
ECG-FM—were adapted using two PEFT methods: Low-Rank
Adaptation (LoRA) and IA³ (Infused Adapter by Inhibiting
and Amplifying Inner Activations) Adapters. The models
were trained on a dataset of 600-sample ECG segments after
per-row z-score normalization. Our findings demonstrate that
the domain-specific ECG-FM model significantly performed the
general-purpose models. All PEFT configurations were highly
efficient, achieving competitive classification performance while
training lesser of the models’ total parameters. This study
concludes that PEFT is a viable and computationally efficient
approach for specializing foundation models for medical signal
analysis, and that in-domain pre-training provides a substantial
performance advantage.
