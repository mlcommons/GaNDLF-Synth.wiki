1. **High-Level Goal**: Create (or adapt) [[ref](https://github.com/mlcommons/GaNDLF-Synth/tree/main/gandlf_synth/models#readme)] a model topology that accepts an image (2D/3D) and a label during the forward pass.
2. **Model Module**: Logic should be hidden from the training manager and handled at the `Model` module level (specifically, the training, validation, test, and predict steps; see the `dcgan` module [[ref](https://github.com/mlcommons/GaNDLF-Synth/blob/main/gandlf_synth/models/modules/dcgan_module.py)] as an example).
3. **Model Initialization**: Implement a function that processes the forward pass, taking an image and label, and merging them through the architecture (see the `forward` function in `dcgan` [[ref](https://github.com/mlcommons/GaNDLF-Synth/blob/7bf9bedb2678fbb6b034d062bc2fd9f06fde5710/gandlf_synth/models/modules/dcgan_module.py#L115)] as an example).
4. **Lightning Module Methods**:
   - Signature: `def test_step(self, batch: object, batch_idx: int) -> torch.Tensor`
   - Batch object: For conditional generation, the input should be `Tuple[image, label]`.
5. **Step Logic**: Implement logic to process the image and label, pass through the model, and compute loss (see the `training_step` for `dcgan` [[ref](https://github.com/mlcommons/GaNDLF-Synth/blob/7bf9bedb2678fbb6b034d062bc2fd9f06fde5710/gandlf_synth/models/modules/dcgan_module.py#L24)] as an example).
6. **Inheritance**: Create a new `LabeledStyleGan` class inheriting from `UnlabeledStyleGanModule` [[ref](https://github.com/mlcommons/GaNDLF-Synth/blob/main/gandlf_synth/models/modules/stylegan_module.py#L21)], and over-ride the necessary methods.
7. **Dataset Object**: Use or modify `LabeledSynthesisDataset` [[ref](https://github.com/mlcommons/GaNDLF-Synth/blob/main/gandlf_synth/data/datasets.py)] to handle input labels.
8. **CSV Data Extractor**: Ensure it processes CSV files with labels correctly, creating a CSV with image paths and associated labels.
9.  **Configuration**: Add a config in `models/configs` [[ref](https://github.com/mlcommons/GaNDLF-Synth/tree/main/gandlf_synth/models/configs)] to handle architecture-specific parameters.
10. **High-Level Remarks and Notes**: 
  - Ensure minimal changes to training and inference managers; they should call methods of constructed objects via factory classes. 
  - Operational logic should be contained within module, dataset, and CSV constructor classes, and should be opaque to managers. 
  - Ensure new classes have coherent interfaces with existing classes.
