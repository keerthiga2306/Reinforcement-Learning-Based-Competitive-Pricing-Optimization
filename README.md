# Reinforcement Learning-Based Competitive Pricing Optimization

## Project Overview

This project focuses on using Reinforcement Learning to optimize delivery fee pricing between two competing food delivery platforms: **Dominos and Pizza Hut**.

The system uses Q-Learning, a Reinforcement Learning algorithm, to learn the best delivery fee strategies by analyzing customer demand, revenue, and profit.

The main objective is to identify suitable pricing strategies that help both platforms improve their business performance in a competitive environment.

## Objectives

- To define two competing food delivery platforms.
- To identify possible delivery fee strategies.
- To simulate customer demand based on delivery fees.
- To calculate revenue and profit for both platforms.
- To implement the Q-Learning algorithm.
- To train the model through multiple episodes.
- To compare the average profits of both platforms.
- To visualize the results using graphs.

## Technologies Used

- Python
- NumPy
- Pandas
- Matplotlib
- Random
- Reinforcement Learning
- Q-Learning Algorithm

## Project Methodology

1. **Environment Setup:** Define two competing food delivery platforms.
2. **Action Selection:** Set possible delivery fees as ₹10, ₹20, ₹30, ₹40, and ₹50.
3. **Customer Demand Calculation:** Calculate customer demand based on the delivery fees of both platforms.
4. **Profit Calculation:** Calculate revenue and profit for each platform.
5. **Q-Table Initialization:** Initialize Q-Tables for both platforms.
6. **Model Training:** Train the Q-Learning model for 1000 episodes.
7. **Performance Evaluation:** Compare rewards, revenue, and average profits.
8. **Data Visualization:** Display the results using graphs.

## Reinforcement Learning Parameters

| Parameter | Value |
|---|---|
| Learning Rate | 0.1 |
| Discount Factor | 0.9 |
| Exploration Rate | 0.2 |
| Training Episodes | 1000 |
| Total Customers | 100 |
| Cost Per Order | ₹15 |

## Key Features

- Competitive pricing simulation.
- Dynamic delivery fee selection.
- Customer demand prediction through simulation.
- Q-Learning-based decision-making.
- Profit and reward comparison.
- Graphical data visualization.

## Expected Outcomes

The project demonstrates how Reinforcement Learning can help competing food delivery platforms explore different pricing strategies and improve their profitability.

It also provides a comparison of the average profits earned by both platforms after the training process.

## Applications

- Food delivery platforms.
- Dynamic pricing systems.
- E-commerce pricing optimization.
- Business decision-making.
- Competitive market analysis.

## Conclusion

This project demonstrates the application of Reinforcement Learning and the Q-Learning algorithm in competitive pricing optimization. By simulating different delivery fee strategies, the system helps analyze customer demand, revenue, and profit. It shows how intelligent decision-making can support better pricing strategies in competitive business environments.

---

**Project Domain:** Machine Learning / Reinforcement Learning

**Algorithm:** Q-Learning
