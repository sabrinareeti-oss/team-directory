import streamlit as st

# Team contact info
team = {
    "Sabrina Riti": {
        "Work Email": "sabrina.riti@quantanite.com",
        "Phone": "+8801626327626"
    },
    "Afroja Akter": {
        "Work Email": "afroja.akter@quantanite.com",
        "Phone": "+8801515631797"
    },
    "Abdullah Samee": {
        "Work Email": "abdullah.samee@quantanite.com",
        "Phone": "+8801911399310"
    },
    "Sheikh Hayder": {
        "Work Email": "sheikh.hayder@quantanite.com",
        "Phone": "+8801739276790"
    },
    "Jannatun Naima": {
        "Work Email": "jannatun.naima@quantanite.com",
        "Phone": "+8801683229633"
    },
    "Hossain Shahnawaj": {
        "Work Email": "hossain.shahnawaj@quantanite.com",
        "Phone": "+8801681939783"
    },
    "Farzana Rahman": {
        "Work Email": "farzana.rahman@quantanite.com",
        "Phone": "+8801689314890"
    },
    "Abdullah Shahed": {
        "Work Email": "abdullah.shahed@quantanite.com",
        "Phone": "+8801644330409"
    },
    "Zahangir Hossain": {
        "Work Email": "zahangir.hossain@quantanite.com",
        "Phone": "+8801911658246"
    },
    "Syedur Rahman": {
        "Work Email": "syedur.rahman@quantanite.com",
        "Phone": "+8801670559802"
    },
    "Naresh Chakma": {
        "Work Email": "naresh.chakma@quantanite.com",
        "Phone": "+8801977186857"
    },
    "Kazi Tawhid": {
        "Work Email": "kazi.tawhid@quantanite.com",
        "Phone": "+880172217500"
    }
}

# Streamlit UI
st.title("Team Contact Directory")

selected = st.selectbox("Select a member", list(team.keys()))

info = team[selected]
st.write("### Contact Details")
st.write(f"**Work Email:** {info['Work Email']}")
st.write(f"**Phone:** {info['Phone']}")
