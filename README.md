# Learning Experience Dashboard (Streamlit)

An interactive Streamlit dashboard and exploratory notebook analyzing a 6-month service-learning and internship experience from `learningexperience.csv`, accompanied by the final report and evaluation presentation.

> --**Streamlit App:** You can observe the streamlt app lift at [Streamlit Dashboard App](https://learning-experience-dashboard.streamlit.app/)
> --**Flask API Evolution:** This Streamlit build is the predecessor to the Flask JSON API + Chart.js dashboard (`learning-experience-dashboard-flask-api`, live at [Flask API Dashboard App](https://learning-experience-dashboard.onrender.com/)).

## Features

- **Interactive Exploration:** Filter and inspect logged learning activities, hours, and reflections in Streamlit via `le_streamlit.py`.
- **Exploratory Analysis:** Reproducible data preparation and visual checks in `notebook_fnl_dtec.ipynb`.
- **Documentation & Deliverables:** Includes the final internship report (`final report dtec.pdf`) and evaluation slides (`Service Learning Experience Evaluation ppt slides.pdf`).

## Repository Structure

```text
learning-experience-dashboard/
├── le_streamlit.py                                # Streamlit dashboard entry point
├── learningexperience.csv                         # Source learning experience dataset
├── notebook_fnl_dtec.ipynb                        # Exploratory analysis and data prep notebook
├── final report dtec.pdf                          # Final service-learning / internship report
├── Service Learning Experience Evaluation ppt slides.pdf  # Evaluation presentation slides
├── requirements.txt                               # Python dependencies
└── README.md                                      # Project documentation
