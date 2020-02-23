# RADTorch Version 1.0.0 QA Progress

## Data Utilities
|    | functionality | result |
|---:|:--------------|:-------|
|  0 | class_to_idx  | PASS   |
|  1 | list_of_files | PASS   |
|  2 | path_to_class | PASS   |
|  3 | root_to_class | PASS   |
|  4 | dataset_from_folder | PASS   |
|  5 | dataset_from_folder.class_to_idx | PASS   |
|  6 | dataset_from_folder.classes | PASS   |
|  7 | dataset_from_folder.info | PASS   |
|  8 | dataset_from_table   | **PENDING**      |
|  9 | dataset_from_table.class_to_idx   | **PENDING**      |
| 10 | dataset_from_table.classes   | **PENDING**      |
| 11 | dataset_from_table.info   | **PENDING**      |


## DICOM Utilities
|    | functionality | result |
|---:|:--------------|:-------|
|  0 | dicom_to_narray  | PASS   |
|  1 | dicom_to_pil | PASS   |
|  2 | window_dicom | PASS   |


## General Utilities
|    | functionality | result |
|---:|:--------------|:-------|
|  0 | getDuplicatesWithCount  | PASS   |

## Models Utilities
|    | functionality | result |
|---:|:--------------|:-------|
|  0 | create_loss_function  | PASS   |
|  1 | create_model | PASS   |
|  2 | model_inference | **PENDING**    |
|  3 | supported_list | PASS   |
|  4 | train_model | PASS   |

## Visualization Utilities

|    | functionality | result |
|---:|:--------------|:-------|
|  0 | plot_confusion_matrix  | PASS   |
|  1 | show_confusion_matrix | PASS   |
|  2 | show_dataloader_sample | **PENDING**      |
|  3 | show_dataset_info | PASS   |
|  4 | show_dicom_sample | **PENDING**      |
|  5 | show_metrics| PASS   |
|  6 | show_nn_roc| PASS   |
|  7 | show_roc| PASS   |





## Image Classification Pipeline

### Functionalities
|    | functionality | result |
|---:|:--------------|:-------|
|  0 | confusion_matrix  | PASS   |
|  1 | dataset_info | PASS   |
|  2 | export_model | PASS   |
|  3 | inference | PASS   |
|  4 | info | PASS   |
|  5 | metrics| PASS   |
|  6 | roc| PASS   |
|  7 | sample | PASS   |
|  8 | train| PASS   |
|  9 | set_trained_model | PASS   |

### Models, Loss functions and Optimizers
|    | test_model   | test_loss        | test_optim   | result   |
|---:|:-------------|:-----------------|:-------------|:---------|
|  0 | vgg16        | NLLLoss          | Adam         | PASS     |
|  1 | vgg16        | NLLLoss          | ASGD         | PASS     |
|  2 | vgg16        | NLLLoss          | RMSprop      | PASS     |
|  3 | vgg16        | NLLLoss          | SGD          | PASS     |
|  4 | vgg16        | CrossEntropyLoss | Adam         | PASS     |
|  5 | vgg16        | CrossEntropyLoss | ASGD         | PASS     |
|  6 | vgg16        | CrossEntropyLoss | RMSprop      | PASS     |
|  7 | vgg16        | CrossEntropyLoss | SGD          | PASS     |
|  8 | vgg19        | NLLLoss          | Adam         | PASS     |
|  9 | vgg19        | NLLLoss          | ASGD         | PASS     |
| 10 | vgg19        | NLLLoss          | RMSprop      | PASS     |
| 11 | vgg19        | NLLLoss          | SGD          | PASS     |
| 12 | vgg19        | CrossEntropyLoss | Adam         | PASS     |
| 13 | vgg19        | CrossEntropyLoss | ASGD         | PASS     |
| 14 | vgg19        | CrossEntropyLoss | RMSprop      | PASS     |
| 15 | vgg19        | CrossEntropyLoss | SGD          | PASS     |
| 16 | resnet50     | NLLLoss          | Adam         | PASS     |
| 17 | resnet50     | NLLLoss          | ASGD         | PASS     |
| 18 | resnet50     | NLLLoss          | RMSprop      | PASS     |
| 19 | resnet50     | NLLLoss          | SGD          | PASS     |
| 20 | resnet50     | CrossEntropyLoss | Adam         | PASS     |
| 21 | resnet50     | CrossEntropyLoss | ASGD         | PASS     |
| 22 | resnet50     | CrossEntropyLoss | RMSprop      | PASS     |
| 23 | resnet50     | CrossEntropyLoss | SGD          | PASS     |
| 24 | resnet101    | NLLLoss          | Adam         | PASS     |
| 25 | resnet101    | NLLLoss          | ASGD         | PASS     |
| 26 | resnet101    | NLLLoss          | RMSprop      | PASS     |
| 27 | resnet101    | NLLLoss          | SGD          | PASS     |
| 28 | resnet101    | CrossEntropyLoss | Adam         | PASS     |
| 29 | resnet101    | CrossEntropyLoss | ASGD         | PASS     |
| 30 | resnet101    | CrossEntropyLoss | RMSprop      | PASS     |
| 31 | resnet101    | CrossEntropyLoss | SGD          | PASS     |
| 32 | resnet152    | NLLLoss          | Adam         | PASS     |
| 33 | resnet152    | NLLLoss          | ASGD         | PASS     |
| 34 | resnet152    | NLLLoss          | RMSprop      | PASS     |
| 35 | resnet152    | NLLLoss          | SGD          | PASS     |
| 36 | resnet152    | CrossEntropyLoss | Adam         | PASS     |
| 37 | resnet152    | CrossEntropyLoss | ASGD         | PASS     |
| 38 | resnet152    | CrossEntropyLoss | RMSprop      | PASS     |
| 39 | resnet152    | CrossEntropyLoss | SGD          | PASS     |
| 39 | resnet152    | CrossEntropyLoss | SGD          | PASS     |
|  40 | inception_v3        | NLLLoss          | Adam         | **PENDING**     |
|  41 | inception_v3        | NLLLoss          | ASGD         | **PENDING**     |
|  42 | inception_v3        | NLLLoss          | RMSprop      | **PENDING**     |
|  43 | inception_v3        | NLLLoss          | SGD          | **PENDING**      |
|  44 | inception_v3        | CrossEntropyLoss | Adam         | **PENDING**     |
|  45 | inception_v3        | CrossEntropyLoss | ASGD         | **PENDING**      |
|  46 | inception_v3        | CrossEntropyLoss | RMSprop      | **PENDING**      |
|  47 | inception_v3        | CrossEntropyLoss | SGD          | **PENDING**      |



## Image Feature Extraction Pipeline



## Cross Validation
