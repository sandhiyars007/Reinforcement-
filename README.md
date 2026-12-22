# Reinforcement-
# Competitive Pricing Optimization Using Reinforcement Learning

## Project Overview

This project implements **Reinforcement Learning (Q-Learning)** to optimize and compare delivery fee pricing strategies between two food delivery platforms: **FoodFast** and **QuickBite**.

The project simulates customer demand based on delivery fees and calculates the revenue and profit of both platforms. Using Q-Learning, both platforms learn pricing strategies through repeated interactions over 1,000 training episodes.

## Objectives

- Implement Q-Learning for competitive pricing optimization.
- Compare two food delivery platforms.
- Analyze customer demand based on delivery fees.
- Calculate revenue and profit for each platform.
- Identify the most profitable platform.
- Visualize pricing and performance comparisons.

## Technologies Used

- Python
- NumPy
- Pandas
- Matplotlib
- Jupyter Notebook

## Reinforcement Learning Concepts

- Agent
- Environment
- State
- Action
- Reward
- Q-Table
- Learning Rate
- Discount Factor
- Exploration Rate (Epsilon)

## Project Configuration

| Parameter | Value |
|---|---|
| Platforms | FoodFast, QuickBite |
| Total Customers | 100 |
| Delivery Fees | ₹10, ₹20, ₹30, ₹40, ₹50 |
| Cost Per Order | ₹15 |
| Learning Rate | 0.1 |
| Discount Factor | 0.9 |
| Initial Epsilon | 0.2 |
| Training Episodes | 1000 |

## Project Workflow

1. Import the required Python libraries.
2. Define two food delivery platforms.
3. Set available delivery fees and customer details.
4. Calculate customer demand.
5. Calculate revenue and profit.
6. Initialize Q-Tables for both platforms.
7. Implement the Q-Learning algorithm.
8. Train both agents for 1,000 episodes.
9. Analyze average profit and customer demand.
10. Visualize the results using Matplotlib.
11. Identify the final pricing strategy.

## Results

### Average Profit Comparison

| Platform | Average Profit |
|---|---:|
| FoodFast | ₹265.52 |
| QuickBite | ₹272.53 |

**Most Profitable Platform:** QuickBite

### Average Customer Demand

| Platform | Average Demand |
|---|---:|
| FoodFast | 50.23 |
| QuickBite | 49.77 |

### Final Pricing Strategy

| Platform | Recommended Delivery Fee |
|---|---:|
| FoodFast | ₹20 |
| QuickBite | ₹20 |

## Visualizations

The project includes the following visualizations:

1. Delivery Fee Selection Distribution
2. Average Profit Comparison
3. Average Customer Demand Share

These visualizations help understand the pricing decisions, profit differences, and customer demand distribution between the two platforms.

## Conclusion

This project demonstrates the application of **Reinforcement Learning using Q-Learning** in competitive pricing optimization.

Both food delivery platforms learn pricing strategies based on customer demand and profit rewards. After 1,000 training episodes, QuickBite achieves a slightly higher average profit than FoodFast.

The project provides a basic simulation of how Reinforcement Learning can be applied to pricing decisions in competitive business environments.

## Author

**Sandhiya R.**

BSc Computer Science with Artificial Intelligence

## License

This project is created for educational and learning purposes.
