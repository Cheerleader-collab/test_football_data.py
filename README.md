import streamlit as st
import pandas as pd

st.title("Football-Data Connection Test")

url = "https://www.football-data.co.uk/mmz4281/2627/E0.csv"

try:
    df = pd.read_csv(url, encoding="latin1")

    st.success("Connected successfully!")

    st.write("Total rows:", len(df))

    st.subheader("Available columns")
    st.write(df.columns.tolist())

    st.subheader("Latest matches")
    st.dataframe(df.tail(10))

except Exception as e:
    st.error(f"Connection failed: {e}")
