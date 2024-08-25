
# Ecos: Prosody Analysis Module

**Ecos** is the prosody analysis module of the **multiNyx** project. It focuses on analyzing speech prosody, including elements such as intonation, stress, and rhythm, which are critical for understanding human communication.

## Key Concepts

1. **Speech Prosody Analysis**:
   - **Ecos** is designed to analyze the prosodic features of speech in audiovisual data. Prosody plays a crucial role in conveying meaning, emotion, and intention in spoken language, making it a vital component of multimodal communication studies.

2. **Integration with Existing Tools**:
   - **Ecos** integrates the [speech_analysis](https://github.com/daedalusLAB/speech_analysis) tool by [RaulKite](https://github.com/RaulKite) to extract detailed speech data. This tool is essential for breaking down speech into analyzable components, such as pitch, duration, and loudness, which are fundamental to prosody.

3. **Data Structuring and Waveform Transformation**:
   - After extracting the speech data, **Ecos** uses a script called `AFEES.R` to structure the data into observations that correspond to individual frames in a video. This structuring allows for a precise temporal analysis of speech features.
   - Additionally, **Ecos** includes an experimental feature within `AFEES.R` that uses cubic splines (`splines()` function in R) to transform the discrete prosodic data into a continuous waveform. This approach enables a more nuanced analysis of speech dynamics over time.

## Software and Tools

- **[speech_analysis by RaulKite](https://github.com/RaulKite/speech_analysis)**:
  - This tool is at the core of **Ecos**'s ability to analyze speech. It provides the detailed breakdown of speech necessary for prosody analysis.

- **`AFEES.R`**:
  - This R script is used to structure the speech data into a format that aligns with video frames, facilitating a frame-by-frame analysis of prosodic features.
  - The script also supports an experimental transformation of prosodic data into a continuous waveform using cubic splines, allowing for advanced analyses of speech patterns.

## Future Directions

- **Ecos** will continue to evolve, incorporating more advanced techniques and tools to enhance the accuracy and depth of prosody analysis in multimodal datasets.
- Ongoing development will focus on refining the integration of existing tools and exploring new methods for analyzing the prosodic aspects of speech in diverse communication contexts.

## Additional Notes

- Users are encouraged to respect the licensing terms of the tools integrated into **Ecos**, particularly `speech_analysis` by RaulKite, which is essential for its operation.
- The experimental features, such as the cubic spline transformation, are subject to further testing and validation as the module develops.

