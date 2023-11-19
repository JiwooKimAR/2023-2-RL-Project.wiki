```python learn_policy.py \```
```--label llama_exp1 \```
```--shot_number 2 \```
```--prompt_format TQ-A \```
```--seed 0 \```
```--train_number 160 \```
```--cand_number 20 \```
```--lr 0.001 \```
```--epochs 10 \```
```--embedding_size 128 \```
```--batch_size 20 \```
```--temperature 0.1 \ ```
```# temperature 0.0은 사용 불가```

epochs를 10으로 설정했지만 두번째 에폭에서 batch loss가 nan이 되어 학습 중단
* nan 발생 원인: 어느정도 학습이 진행되면 선택되지 않는 shot 후보들의 log probability가 극한의 낮은 값이 나옴. 
현재처럼 nan이 나오면 학습을 중단시키거나(기존코드), underflow가 발생하지 않도록 log prob의 limit을 설정하는 방법을 사용해봐도 될듯