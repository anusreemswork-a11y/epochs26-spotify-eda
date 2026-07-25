
Spotify Tracks Dataset – Data Visualization & Storytelling

 Dataset Overview
- **Source:** Spotify Tracks Dataset  
- **Records:** Thousands of songs with attributes like popularity, danceability, energy, valence, tempo, loudness, acousticness, instrumentalness, and genre.  
- **Objective:** Explore audio features and popularity trends using Python visualization libraries (Matplotlib & Seaborn).  



 Visualizations & Insights

 1. Histogram – Track Popularity Distribution
 <img width="905" height="596" alt="image" src="https://github.com/user-attachments/assets/9507fb94-7c9d-4b7c-8b7c-72b14ba1b4ac" />

- Most tracks have **low popularity (0–10)**.  
- A few tracks reach **very high popularity (>80)**.  
- **Insight:** Popularity follows a **long‑tail distribution** — only a handful of songs dominate streams.

 2. Heatmap – Correlation Between Audio Features
<img width="1014" height="788" alt="image" src="https://github.com/user-attachments/assets/405439b5-3f17-46c7-947e-f047b333c4ef" />

- **Energy ↔ Loudness:** Strong positive correlation.  
- **Energy ↔ Acousticness:** Strong negative correlation.  
- **Danceability ↔ Valence:** Moderate positive correlation.  
- **Insight:** Audio features cluster into groups that define **intensity** and **emotional tone**.



3. Pairplot – Multi‑Feature Relationships
<img width="1231" height="1275" alt="image" src="https://github.com/user-attachments/assets/99bb46c8-820d-4071-af79-e1b0564d0ce1" />

- **Energy vs Danceability:** Clear upward trend.  
- **Valence vs Energy:** Moderate positive relationship.  
- **Popularity:** Scattered, weak correlation with features.  
- **Insight:** Technical attributes shape sound, but **popularity depends on external factors**.



 4. Boxplot – Popularity by Genre
<img width="1240" height="814" alt="image" src="https://github.com/user-attachments/assets/46607df6-34e3-4e9c-abca-1fad7c54d3be" />
  
- **Pop, Hip‑Hop, EDM:** Higher median popularity.  
- **Classical, Jazz, Metal:** Lower median but consistent.  
- **Insight:** Mainstream genres dominate, but **hits can emerge from any style**.



5. Scatter Plot – Danceability vs Energy by Genre
<img width="1069" height="2441" alt="image" src="https://github.com/user-attachments/assets/861749df-09fa-4946-aa29-128c851af6a3" />

- **EDM, Pop, Hip‑Hop:** High energy + high danceability.  
- **Classical, Jazz:** Low energy + low danceability.  
- **Rock/Metal:** High energy but moderate danceability.  
- **Insight:** **Energy and danceability rise together**, shaping listener engagement.



 6. Bar Chart – Top Artists by Average Popularity
<img width="1031" height="547" alt="image" src="https://github.com/user-attachments/assets/9aa35d74-5de2-45d1-90f4-099926b28daf" />

- A handful of artists (e.g., Sam Smith, Bad Bunny, Harry Styles) consistently achieve high popularity.  
- **Insight:** **Artist reputation and cultural reach** drive sustained success.


 Overall Conclusions
- Popularity is **skewed** — few songs dominate while most remain niche.  
- **Energy, loudness, acousticness** define sonic intensity.  
- **Danceability and valence** shape emotional tone.  
- **Mainstream genres** dominate popularity, but diversity ensures hits can come from anywhere.  
- **High‑energy tracks** are generally more danceable.  
- **Top artists** sustain consistently high popularity, reflecting brand power and loyal audiences.  

