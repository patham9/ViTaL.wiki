Welcome to the ViTaL wiki!

Uses HD vectors for NAL-based reasoning.
Using random projections for compound term encodings as in ANSNA, but building on multi-modal embedding models.
Term embedding similarity is used for similarity based evidence evaluation (positive evidence) and automatically used in syllogistic reasoning (as a third premise demanding a second implicit inference step to apply NAL-2 similarity). To be efficient (as the syllogistic reasoning cannot be based on identical common term anymore), Hierarchical Navigable Small Worlds algorithm is used.