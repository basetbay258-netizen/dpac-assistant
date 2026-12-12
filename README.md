# dpac-assistant
Research prototype for human-AI diagnostic support in aircraft maintenance.

import streamlit as st

st.set_page_config(
    page_title="DPAC Assistant",
    page_icon="✈️",
    layout="centered"
)

st.title("✈️ DPAC Assistant")
st.caption("Research Prototype v0.1 | Aircraft Maintenance")

st.warning(
    "Research prototype only. This tool does not authorize "
    "maintenance, approve repairs, or release aircraft to service."
)

st.header("1. Defect Information")

with st.form("diagnostic_form"):
    aircraft = st.selectbox(
        "Aircraft Type",
        ["A320", "A300", "A300-600", "A330", "Other"]
    )

    ata = st.text_input("ATA Chapter (if known)")
    defect = st.text_area("Defect Description")
    observations = st.text_area("Physical Observations")
    evidence = st.selectbox(
        "Evidence Source",
        [
            "Direct physical observation",
            "Maintenance documentation",
            "Previous maintenance history",
            "Verbal report",
            "Other / Not established"
        ]
    )

    reference_status = st.selectbox(
        "Approved technical reference checked?",
        [
            "Yes - applicability and revision checked",
            "No",
            "Not yet verified"
        ]
    )

    missing_data = st.text_area(
        "Missing Information or Uncertainties"
    )

    submitted = st.form_submit_button("Assess DPAC Dimensions")

if submitted:
    st.header("2. DPAC Assessment")

    if not defect.strip():
        st.error("Please enter a defect description.")
    else:
        st.subheader("Case Summary")
        st.write("Aircraft:", aircraft)
        st.write("ATA:", ata if ata else "Not provided")
        st.write("Defect:", defect)
        st.write("Observations:", observations or "Not provided")

        st.subheader("Five DPAC Dimensions")

        st.markdown("**1. Evidence Provenance**")
        st.write("Evidence source:", evidence)

        st.markdown("**2. Uncertainty Representation**")
        st.write(
            missing_data if missing_data
            else "No missing information declared. "
                 "This does not mean uncertainty is absent."
        )

        st.markdown("**3. Expert Contestability**")
        st.write(
            "Has an appropriately qualified expert reviewed "
            "and challenged the diagnostic interpretation?"
        )

        st.markdown("**4. Authority Calibration**")
        st.write("Technical reference status:", reference_status)
        st.write(
            "AI-generated suggestions must not replace approved "
            "maintenance data or authorized human decisions."
        )

        st.markdown("**5. Escalation and Accountability**")
        st.write(
            "Unresolved uncertainty or missing evidence should "
            "be referred to the appropriate authorized personnel."
        )

        st.divider()
        st.success("DPAC assessment record generated.")

        st.info(
            "This prototype does not diagnose the aircraft, "
            "recommend a repair, or authorize maintenance."
        )
