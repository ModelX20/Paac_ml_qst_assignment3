# Model Checkpoints

Saved surrogate models are stored in the `models/` folder as `.pkl` files.

To load the saved model, run:

loaded_model = NQubitSurrogate.load(track='final', n_qubits=3)
