# Experiment

## Experiment method
We use 100 rounds of games as a benchmark, using each agent as the first player and second player to compete, and finally judge the performance of the Agent by comparing the game results.

## Result table
|                       |  Average Score  |  Winning Rate  |
| :-------------------: | :-------------: | :------------: |
| A* VS Original MinMax |  12.57 VS 13.96 |   39% VS 61%   |
| Original MinMax VS A* |  13.96 VS 12.39 |   61% VS 39%   |
| DQN VS Original MinMax|  4.59 VS 16.17 |   0% VS 100%   |
| Original MinMax VS DQN|  16.06 VS 4.46 |   100% VS 0%   |
| A* VS DQN             |  16.05 VS 5.07 |   100% VS 0%   |
| DQN VS A*             |  5.99 VS 16.09 |   1% VS 99%   |
| A* VS Final MinMax    |  12.51 VS 13.21 |   44% VS 55%   |
| Final MinMax VS A*    |  14.07 VS 11.97 |   60% VS 40%   |
| DQN VS Final MinMax   |  5.31 VS 16.27 |   0% VS 100%   |
| Final MinMax VS DQN   |  15.97 VS 5.12 |   99% VS 1%   |

## 
### A* VS Original MinMax
![aStar-VS-MinMaxO](https://github.com/COMP90054-2024s1/a3-group29/assets/110113543/2d6286d0-3d55-41e5-b738-702ca7ca63b5)

### Original MinMax VS A*
![MinMaxO-VS-aStar](https://github.com/COMP90054-2024s1/a3-group29/assets/110113543/25518011-c2df-43a9-ab17-ea8fe0945e7b)

### DQN VS Original MinMax
![DQN-VS-Original-MinMax](https://github.com/COMP90054-2024s1/a3-group29/assets/110113543/7ddc6f0c-1d01-4bd8-bd6b-00389eb6fb1a)

### Original MinMax VS DQN
![Original-MinMax-VS-DQN](https://github.com/COMP90054-2024s1/a3-group29/assets/110113543/813d600c-9d3a-47c4-8974-42918070c106)

### A* VS DQN
![aStar-VS-DQN](https://github.com/COMP90054-2024s1/a3-group29/assets/110113543/7ecf8150-4731-4e01-87df-4e3e68428ee5)

### DQN VS A*
![DQN-VS-aStar](https://github.com/COMP90054-2024s1/a3-group29/assets/110113543/86283170-c783-44b0-a741-e13ee8ba3943)

### A* VS Final MinMax 
![aStar-VS-MinMax](https://github.com/COMP90054-2024s1/a3-group29/assets/110113543/21c3ca64-5fbd-439e-bbff-7c19a559003c)

### Final MinMax VS A*
![MinMax-VS-aStar](https://github.com/COMP90054-2024s1/a3-group29/assets/110113543/6fd917b4-d9a2-43a5-841e-15f6b538f7a3)

### DQN VS Final MinMax
![DQN-VS-Final-MinMax](https://github.com/COMP90054-2024s1/a3-group29/assets/110113543/c8248999-f5ca-456e-bf4e-fe327b2e5545)

### Final MinMax VS DQN
![Final-MinMax-VS-DQN](https://github.com/COMP90054-2024s1/a3-group29/assets/110113543/5cf1c8fd-c746-45b9-9b1f-5acc32de4cbf)



## 
## Summary
At the beginning, by comparing three agents using different technologies to play against each other, based on the results, we found that the MinMax algorithm performed relatively well in this game. Therefore, we focus on improving the performance of the MinMax agent by modifying the heuristic function in the A* agent as the evaluation function in the MinMax agent. We found that this version of the MinMax agent performed better than the original three agents. So we choose this version of MinMax agent to compete on server.