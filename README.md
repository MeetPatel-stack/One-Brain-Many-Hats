# One Brain, Many Hats:
## Problem Statement

Training a separate large language model (LLM) for every single task—like Math, SQL, and Event Extraction—takes too much memory, compute, and money. On the other hand, using a single base model or training one "mixed" adapter on all tasks at once often hurts performance because the tasks can interfere with each other. 

The goal of this project is to test a simpler and smarter middle ground: **using one base model (`Qwen 2.5-3B`) with multiple lightweight specialist LoRA adapters ("hats") and a fast router** that automatically picks the right hat for each user query—giving us better accuracy without the cost of running multiple big models.

## Credits
Before jumping into the results, I would like to give credit to **ChatGPT** for helping me write and debug the code, boosting my productivity, and making it possible to tackle a project like this smoothly. I am also very thankful to the writers of various **Medium blogs** on LLM fine-tuning and LoRA—reading those articles helped me properly understand the concepts and workflow behind this project.

---

For the step-by-step notebook breakdown and Colab links, check out [NOTEBOOKS_REPORT.md](/notebooks_report.md).

---
## Results/Analysis
## Performance Comparison

Across all three tasks—**Math**, **SQL**, and **Event Extraction**—the **Specialized LoRA (with Router)** clearly outperformed both the Base Model and the Mixed LoRA. In Math and Event Extraction, the scores followed a clean progression (`Base < Mixed < Specialist`), while in SQL, the Mixed LoRA dipped slightly below the Base Model before the Specialist LoRA pushed it well ahead.

Below are the visual comparisons for each field (comparing Base, Mixed, and Specialist setups):

### 1. Math Accuracy
- **Base Model:** `40.33%`
- **Mixed LoRA:** `65.67%`
- **Specialist LoRA:** `80.00%`

![Math Accuracy Bar Chart](images/math_acc.png)

### 2. SQL Score (Out of 5)
- **Base Model:** `3.83` / 5
- **Mixed LoRA:** `3.61` / 5
- **Specialist LoRA:** `4.16` / 5

![SQL Score Bar Chart](images/sql_score.png)

### 3. Event Extraction (Overall Score)
- **Base Model:** `56.00%`
- **Mixed LoRA:** `69.00%`
- **Specialist LoRA:** `82.67%`

![Event Extraction Score Bar Chart](images/event_extraction.png)

---

## Latency Comparison

Accuracy is great, but speed matters too when running a model in real life. In **Notebook 12**, I used **10 examples** to measure the generation time and compare how fast each setup runs.

The bar chart below shows the total time taken for **10 predictions** across all three approaches:

- **Base Model:** `215` sec
- **Mixed LoRA:** `165` sec
- **Routed Specialist LoRA:** `223` sec total
  - **Routing Latency:** `0.25` sec
  - **Generation Latency:** `222` sec

![Latency Comparison Bar Chart (10 Predictions)](images/latency_comparision.png)

---

## Conclusion

This project showed that instead of training one giant model or using a single mixed adapter for everything, giving one base model (`Qwen 2.5-3B`) multiple **specialist LoRA "hats"** paired with a simple router works much better. The specialist setup beat both the base model and the mixed adapter on every single task, while adding almost zero routing overhead (`0.25` sec for 10 queries). Overall, it was a great learning experience in fine-tuning, evaluation, and balancing accuracy with latency.