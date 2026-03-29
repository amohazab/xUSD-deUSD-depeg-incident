# 📊 Oracle Counterfactual Analysis

This repository contains code and data used to analyze oracle behavior and liquidation dynamics during a stablecoin depeg event.

## 📁 Project Structure

### 1. `Oracle_counter.ipynb`

Main simulation notebook. It includes:

- data collection from:
  - Morpho markets
  - Curve pools
- data preprocessing
- implementation of different oracle designs
- counterfactual analysis:
  - simulating liquidations under different oracle mechanisms
  - testing different liquidity multipliers

For more context and results:

- [Medium Article](https://medium.com/@amin.mohazab/stable-coins-depeg-disasters-oracle-failure-or-liquidity-shortage-2d84bc2c3865?postPublishedType=repub)
- [Dune Dashboard](https://dune.com/milt_frid/nov2025-depeg-incident-in-morpho)

## 📂 Data Files

- `curve_0`  
  Data fetched from the Curve pool `deUSD/USDC`.

- `market_oracle`  
  Data fetched from Morpho for the `sdeUSD/USDC` market during the depeg incident.

- `df_full_0`  
  Complete dataset obtained by merging the two sources above.

## 🧠 Purpose

This project studies how different oracle designs and liquidity conditions affect liquidation/bad debt outcomes during a majr depeg event.
