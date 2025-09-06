# Hotel Room Segmentation using LLM-Powered Feature Engineering and K-Means Clustering

## Contributors
- Thanan Kangsawiwat  
- Saran Chotipradit
- Chutimon Cherdpongthakitt

---

## Project Overview
Hotel room descriptions online are usually **unstructured text**, making it difficult to compare or analyze at scale.  
For example: comparing "Deluxe Room" vs "Superior Room" or segmenting hundreds of rooms across hotels.

This project develops an **automated segmentation model** that:
1. Collects hotel room data (25 hotels in Hua Hin) via **web scraping**.  
2. Uses an **LLM (GPT-3.5)** to transform unstructured descriptions into structured features.  
3. Applies **text embeddings** + **K-Means clustering** to group similar rooms.  
4. Generates **room personas** (e.g., *"mid-sized room with pool view"*).  

---

## Challenge
- Room names and descriptions vary by hotel.  
- Lack of standard format prevents straightforward comparison.  
- Manual labeling and segmentation is time-consuming.

---

## Solution
- **Data Collection**: Scraped room data & amenities from booking websites using `Selenium`.  
- **Feature Engineering**: Leveraged LLM (GPT-3.5) to convert free-text descriptions into structured features.  
- **Clustering**: Used text embeddings + `K-Means` to group similar rooms. Six optimal clusters were identified.  
- **Insights**: Derived clear market segments that hotels can use for **competitor analysis, pricing strategy, and product design**.  

---

## Impact
- Turned messy hotel descriptions into **actionable insights**.  
- Identified **6 clear room clusters** for Hua Hin hotels.  
- Enabled better:
  - Competitor benchmarking  
  - Targeted marketing  
  - Strategic pricing  

---

## Repository Structure
```
hotel-room-segmentation-llm-kmeans/
│── data/                   # Raw and cleaned datasets (JSON, CSV)
│── notebooks/              # Jupyter Notebooks (scraping, feature engineering, clustering)
│── src/                    # Python scripts (preprocessing, clustering, visualization)
│── results/                # Clustering results, plots, cluster summaries
│── README.md               # Project documentation
```

---

## Tech Stack
- **Web Scraping**: Selenium, BeautifulSoup  
- **NLP / Feature Engineering**: OpenAI GPT-3.5, Text Embeddings  
- **Clustering**: K-Means, Scikit-learn  
- **Visualization**: Matplotlib, Seaborn  
- **Language**: Python  

---

## How to Run
1. Clone the repository:
   ```bash
   git clone https://github.com/<your-username>/hotel-room-segmentation-llm-kmeans.git
   cd hotel-room-segmentation-llm-kmeans
   ```

2. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```

3. Run data scraping:
   ```bash
   python src/scrape_hotels.py
   ```

4. Run feature engineering + clustering:
   ```bash
   jupyter notebook notebooks/feature_engineering_and_clustering.ipynb
   ```

5. View results in `/results`.

---

## Example Result
- **Cluster 1**: Budget rooms with basic amenities  
- **Cluster 2**: Mid-size rooms with city view  
- **Cluster 3**: Deluxe pool-access rooms  
- **Cluster 4**: Suites with sea view  
- **Cluster 5**: Family rooms & multi-bedroom villas  
- **Cluster 6**: Luxury premium rooms with large space  

---

## License
This project is for **educational and research purposes only**.  
