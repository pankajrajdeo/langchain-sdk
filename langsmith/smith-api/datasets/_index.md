---
title: "langsmith/smith-api/datasets"
description: "Index of 32 pages and 0 subdirectories under langsmith/smith-api/datasets."
category: "index"
tags: [index, langsmith, smith-api, datasets]
---

# langsmith/smith-api/datasets

32 pages here.

## Files

- [Clone dataset](clone-dataset.md) - Copy examples from a source dataset into an existing target dataset.
- [Create comparative experiment](create-comparative-experiment.md) - Create a comparative experiment.
- [Create dataset](create-dataset.md) - Create a new dataset.
- [Delete comparative experiment](delete-comparative-experiment.md) - Delete a specific comparative experiment.
- [Delete dataset](delete-dataset.md) - Delete a specific dataset.
- [Delete datasets](delete-datasets.md) - Delete multiple datasets.
- [Diff dataset versions](diff-dataset-versions.md) - Get diff between two dataset versions.
- [Download dataset csv](download-dataset-csv.md) - Download a dataset as CSV format.
- [Download dataset jsonl](download-dataset-jsonl.md) - Download a dataset as CSV format.
- [Download dataset openai ft](download-dataset-openai-ft.md) - Download a dataset as OpenAI Jsonl format.
- [Download dataset openai](download-dataset-openai.md) - Download a dataset as OpenAI Evals Jsonl format.
- [Fetch experiment runs for dataset examples](fetch-experiment-runs-for-dataset-examples.md) - Returns a paginated page of dataset examples with runs from the requested experiments. Response uses the canonical {items, next_cursor} envelope.
- [Fetch shared experiment runs for dataset examples](fetch-shared-experiment-runs-for-dataset-examples.md) - Public share-token variant of POST /v2/datasets/{dataset_id}/experiment-runs. Returns a paginated page of dataset examples with runs from the requested experiments. Selecting INSERTED_AT returns HTTP...
- [Generate](generate.md) - Generate synthetic examples for a dataset.
- [Get dataset splits](get-dataset-splits.md) - List the split names a dataset's examples belong to.
- [Get dataset version](get-dataset-version.md) - Get dataset version by as_of or exact tag.
- [Get dataset versions](get-dataset-versions.md) - Get dataset versions.
- [List dataset versions](list-dataset-versions.md) - Returns one page of the versions of a dataset, newest first. A version is the state of the dataset after a change to its examples; its as_of is the time of that change, and its tags are the tags...
- [List datasets](list-datasets.md) - Returns one page of the datasets in the workspace, filtered and sorted by the query parameters. Pass the next_cursor of a response as cursor, with the same filters and sort, to get the next page...
- [Read dataset share state](read-dataset-share-state.md) - Get a dataset's share token.
- [Read dataset](read-dataset.md) - Get a specific dataset.
- [Read datasets stream](read-datasets-stream.md) - Stream all datasets by query params and owner as JSON patches.
- [Read datasets](read-datasets.md) - Get all datasets by query params and owner.
- [Read examples with runs](read-examples-with-runs.md) - Fetch examples for a dataset, and fetch the runs for each example if they are associated with the given session_ids.
- [Share dataset](share-dataset.md) - Share a dataset publicly and return its share token.
- [Studio experiment](studio-experiment.md) - /langsmith/langsmith-platform-openapi.json post /api/v1/datasets/studio_experiment
- [Unshare dataset](unshare-dataset.md) - Stop sharing a dataset.
- [Update dataset splits](update-dataset-splits.md) - Add examples to a split, or remove them from it.
- [Update dataset version](update-dataset-version.md) - Tag a dataset version.
- [Update dataset](update-dataset.md) - Update a dataset.
- [Upload csv dataset](upload-csv-dataset.md) - Create a new dataset from a CSV or JSONL file.
- [Upload experiment](upload-experiment.md) - Upload an experiment that has already been run.
