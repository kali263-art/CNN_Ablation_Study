## Challenges I Faced
Initially, my ablation experiment risked data leakage due to accidentally exposing my model to test data early during training/validation. I also lacked a dedicated validation set, resulting in a biased validation signal.

<br>

<img width="626" height="128" alt="image" src="https://github.com/user-attachments/assets/95df7383-c7ee-4597-91e2-a93e8eb67ed5" />

<br>
Fix: In my refined experiment, I corrected this by randomly splitting the full training dataset into a validation set (10k images) and a training dataset (50k images). 
I also made sure to keep the test set untouched until the final evaluation.

<img width="736" height="340" alt="image" src="https://github.com/user-attachments/assets/2dca9f8c-4799-462f-8dd2-2dc4804425c7" />

<br> 

As my first Jupyter Notebook experiment, I originally trained each ablation independently to gather performance metrics.
<br>
Fix: In order to streamline training for all 4 ablations, I developed a shared experiment loop that exported each ablation's metrics into checkpoints/ablation_results.csv.

