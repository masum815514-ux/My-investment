import streamlit as st
import pandas as pd

# অ্যাপের শিরোনাম
st.set_page_config(page_title="ইনভেস্টমেন্ট ট্র্যাকার", layout="centered")
st.title("💰 আমার ইনভেস্টমেন্ট ট্র্যাকার")

# সাইডবারে ইনপুট অপশন
st.sidebar.header("নতুন ইনভেস্টমেন্ট যোগ করুন")
asset = st.sidebar.text_input("কোথায় ইনভেস্ট করেছেন?", placeholder="যেমন: গোল্ড, শেয়ার")
amount = st.sidebar.number_input("টাকার পরিমাণ", min_value=0, step=500)
date = st.sidebar.date_input("তারিখ")

# ডাটা স্টোর করার জন্য একটি সেশন স্টেট (Session State)
if 'investments' not in st.session_state:
    st.session_state.investments = []

if st.sidebar.button("যোগ করুন"):
    if asset and amount > 0:
        st.session_state.investments.append({"তারিখ": date, "খাত": asset, "পরিমাণ": amount})
        st.sidebar.success("সফলভাবে যোগ হয়েছে!")
    else:
        st.sidebar.error("সঠিক তথ্য দিন")

# ডাটা দেখানো
if st.session_state.investments:
    df = pd.DataFrame(st.session_state.investments)
    
    # সামারি কার্ডস
    total_invested = df["পরিমাণ"].sum()
    st.metric(label="মোট বিনিয়োগ", value=f"{total_invested} টাকা")
    
    # ডাটা টেবিল
    st.subheader("আপনার বিনিয়োগের তালিকা")
    st.table(df)
    
    # ডিলিট করার অপশন
    if st.button("সব ডাটা মুছে ফেলুন"):
        st.session_state.investments = []
        st.rerun()
else:
    st.info("এখনও কোনো ইনভেস্টমেন্ট যোগ করা হয়নি। বামদিকের মেনু থেকে যোগ করুন।")
    
