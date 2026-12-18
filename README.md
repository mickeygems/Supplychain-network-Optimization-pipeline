## Supply Chain Optimisation with Python 
*Finding the optimal locations of your manufacturing facilities to meet your customers’ demand and reduce production costs*

<p align="center">
  <a href="https://www.samirsaci.com/supply-chain-optimization-with-python/"><img align="center" src="https://www.samirsaci.com/content/images/size/w1200/2025/12/temp-49.png"></a>
</p>

This repo presents a simple methodology using Linear Programming for Supply Chain Optimisation, considering
- Fixed production costs of your facilities ($/Month)
- Variable production costs per unit produced ($/Unit)
- Shipping costs ($)
- Customer’s demand (Units)



#### Problem Statement
As the Head of Supply Chain Management of an international manufacturing company, you want to redefine the Supply Chain 
Network for the next coming years, taking into account the recent increase in shipping costs and demand forecasts.
<p align="center">
  <a href="https://www.samirsaci.com/supply-chain-optimization-with-python/"><img align="center" src="https://www.samirsaci.com/content/images/2025/12/image-767.png"></a>
</p>



### Files
- `Supply Chain Optimization.ipynb` - Jupyter notebook with step-by-step analysis
- `supply_chain_optimization.py` - Standalone Python script

### Getting Started
```bash
# Install dependencies
uv sync

# Run the Python script
uv run python supply_chain_optimization.py

# Or launch Jupyter notebook
uv run jupyter notebook
```

### Dependencies
- pandas
- pulp
- openpyxl
- jupyter




