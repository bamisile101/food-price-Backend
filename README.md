# FoodcastNG — ML Food Price Prediction App

**Machine Learning for Future Food Price Prediction**  
Final Year Project · Software Engineering · Matric No: SEN/20/5095

---

## About

A web-based food price forecasting application for Southwest Nigeria using XGBoost regression on WFP market data (2010–2023). Covers 6 staple commodities across 6 states.

**Commodities:** Rice, Beans, Garri, Yam, Tomato, Spaghetti  
**States:** Lagos, Oyo, Ogun, Osun, Ondo, Ekiti  
**Algorithm:** XGBoost (Gradient Boosting)  
**Data Source:** WFP Nigeria via Humanitarian Data Exchange (HDX)

---

## Deploy for Free

### Option 1: Vercel (Recommended)
1. Install Vercel CLI: `npm i -g vercel`
2. From this folder run: `vercel`
3. Follow prompts — it will give you a live URL in ~30 seconds

### Option 2: Netlify
1. Go to [netlify.com](https://netlify.com)
2. Drag and drop this entire folder onto the Netlify dashboard
3. Your site is live instantly

### Option 3: GitHub Pages
1. Create a new GitHub repository
2. Push all files in this folder to the `main` branch
3. Go to Settings → Pages → Source: `main` branch → `/root`
4. Your site will be at `https://yourusername.github.io/repo-name`

---

## Files

| File | Description |
|------|-------------|
| `index.html` | Main application (single-page app) |
| `model_data.js` | Pre-computed XGBoost model results and forecasts |
| `vercel.json` | Vercel deployment config |
| `netlify.toml` | Netlify deployment config |

---

## Model Details

- **Features:** 6-month price lags, 3-month rolling mean, temporal trend index
- **Hyperparameters:** n_estimators=200, max_depth=3, lr=0.05, subsample=0.8
- **Evaluation:** RMSE, MAE, MAPE, R² on 20% held-out test set
- **Forecast horizon:** 6 months with 95% confidence intervals

---

## Academic Reference

> Author (2023). *Machine Learning for Future Food Price Prediction in Southwest Nigeria.* BTech Final Year Project, Department of Software Engineering.
