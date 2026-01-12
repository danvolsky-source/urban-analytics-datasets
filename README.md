# urban-analytics-datasets
Curated urban analytics datasets from Hugging Face for GALOR Urban Intelligence Platform - population, housing, infrastructure data

## 📊 Datasets Collection

This repository contains curated datasets from [Hugging Face](https://huggingface.co/datasets) for urban analytics, policy impact analysis, and city intelligence research.

### 🏙️ Population & Demographics

#### 1. [Global-Population-Data](https://huggingface.co/datasets/iamramzan/Global-Population-Data)
- **Source**: iamramzan/Global-Population-Data
- **Description**: Global population data by countries and dependencies
- **Format**: CSV
- **Size**: 10.3 kB (240 rows)
- **Fields**: Location, Population, % of World, Date

#### 3. [Global Health, Nutrition and Population Statistics](https://huggingface.co/datasets/Mahadih534/Global_Health-Nutrition-And-Population-Statistics)
- **Source**: Mahadih534/Global_Health-Nutrition-And-Population-Statistics  
- **Description**: World Bank data on global health, nutrition, and population
- **Size**: 100K+ records
- **Use Cases**: Health policy analysis, demographic trends

#### 4. [Population in Largest Cities](https://huggingface.co/datasets/electricsheepafrica/Population-in-the-largest-city-percentage-of-urban-population)
- **Source**: electricsheepafrica
- **Description**: Population percentage in largest cities
- **Use Cases**: Urban concentration analysis, city growth trends

### 🏘️ Housing & Real Estate

#### 5. [Airbnb Global Dataset](https://huggingface.co/datasets/kraina/airbnb)
- **Source**: kraina/airbnb
- **Description**: Comprehensive Airbnb listings data
- **Size**: 103k records
- **Use Cases**: Housing market analysis, rental price trends, tourism impact

#### 6. Airbnb USA Cities
Detailed Airbnb data for major US cities:
- [Denver](https://huggingface.co/datasets/michaelmallari/airbnb-usa-co-denver)
- [Austin](https://huggingface.co/datasets/michaelmallari/airbnb-usa-tx-austin)
- [Nashville](https://huggingface.co/datasets/michaelmallari/airbnb-usa-tn-nashville)
- [New York](https://huggingface.co/datasets/michaelmallari/airbnb-usa-ny-newyork)
- [Portland](https://huggingface.co/datasets/michaelmallari/airbnb-usa-or-portland)

### 🏢 Urban Infrastructure

#### 9. [NYC Sensitive Sites](https://huggingface.co/datasets/psalama/NYC_sensitive_sites)
- **Source**: psalama/NYC_sensitive_sites
- **Description**: Sensitive infrastructure sites in New York City
- **Size**: 2.04k records
- **Use Cases**: Urban planning, safety analysis, infrastructure mapping

## 🚀 Usage

All datasets are sourced from Hugging Face and can be accessed via:

```python
from datasets import load_dataset

# Load global population data
dataset = load_dataset("iamramzan/Global-Population-Data")

# Load Airbnb data
airbnb_data = load_dataset("kraina/airbnb")
```

## 📝 License

Each dataset retains its original license from Hugging Face. Please refer to the individual dataset pages for specific licensing information.

## 🔗 Related Projects

- [GALOR-AI](https://github.com/danvolsky-source/GALOR-AI) - Urban Intelligence Platform
- [GALOR Cloudflare Pages](https://glaor-ai.pages.dev) - Live deployment

## 📚 For GALOR Project

These datasets support the GALOR (Urban Intelligence Platform) project for:
- Policy impact analytics
- Urban development analysis  
- Housing market trends
- Infrastructure planning
- Population dynamics research
