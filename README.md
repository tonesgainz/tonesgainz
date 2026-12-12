# Tony Lo

**Co-founder & CEO at [IntelFactor](https://intelfactor.ai) · Manufacturing software & edge systems**

I build software for factory inspections. An operator needs to keep working when the network drops. A buyer reviewing the order later needs to know which photos, measurements, and corrections belong to that lot. I work on both sides of that handoff.

[LinkedIn](https://linkedin.com/in/tonenv) · [IntelFactor Order Assurance Pilot](https://www.intelfactor.ai/pilot/) · [Edge Inference](https://github.com/tonesgainz/edge-inference)

## Engineering at IntelFactor

### Offline inspection capture · Python, SQLite, S3

I helped build the [inspection store and background sync worker](https://github.com/tonesgainz/edge-inference/commit/d4d0d8d534fd36154393cccfaf7f3d711fb5d3a4). The station saves each inspection locally. A worker uploads the images before posting the record to the cloud. Failed uploads stay available for retry.

What if every slot in a batch goes to an upload that’s still waiting to retry? [This test](https://github.com/tonesgainz/edge-inference/blob/2b3e37ca37058793be2e4fec5e27d6cd31b6aa8c/tests/test_sync_inspections.py#L201) puts three delayed uploads ahead of a new inspection and checks that the new one gets through.

### Machine health monitoring · MQTT, Python, SQLite

I contributed to the [maintenance API and sensor ingestion service](https://github.com/tonesgainz/edge-inference/commit/37944e4f5d1182756755ab1e242460d2de36612d). We compare vibration, current, and acoustic readings against a baseline for each machine and sensor type. The [baseline calculation](https://github.com/tonesgainz/edge-inference/blob/2b3e37ca37058793be2e4fec5e27d6cd31b6aa8c/packages/ingestion/sensor_service.py#L329) excludes the newest readings so a spike can’t immediately redefine what looks normal.

## Two demos you can run locally

Both use synthetic data and standard libraries. No hardware or API keys required.

[**Chowinator**](https://github.com/tonesgainz/chowinator-rust-demo) · Rust &nbsp; [![Rust checks](https://github.com/tonesgainz/chowinator-rust-demo/actions/workflows/ci.yml/badge.svg)](https://github.com/tonesgainz/chowinator-rust-demo/actions/workflows/ci.yml)

Should a research claim advance to replication? I used a [`BTreeMap` keyed by lab](https://github.com/tonesgainz/chowinator-rust-demo/blob/2eea60d7b3b99bff880f4f920fa95cfb67cf44af/src/main.rs#L32-L55) to count each source once and print the explanation in a stable order. In the sample, counting a duplicate report would change the decision from `Hold` to `Advance`.

[**Production Proof**](https://github.com/tonesgainz/intelfactor-production-proof) · Python &nbsp; [![Python tests](https://github.com/tonesgainz/intelfactor-production-proof/actions/workflows/tests.yml/badge.svg)](https://github.com/tonesgainz/intelfactor-production-proof/actions/workflows/tests.yml)

This tool checks inspection records for a manufacturing lot. An inspection that predates a repair can’t verify the fix. The [regression tests](https://github.com/tonesgainz/intelfactor-production-proof/blob/a1a2ae90a494ee064398615736f599120d2c41a1/tests/test_passport.py#L75-L89) check the order of events across time zones before a lot can move to human review.

## Earlier projects

- **2025 · [Los Angeles wildfire dashboard](https://github.com/tonesgainz/la-wildfire-ej-dashboard-main/blob/main/App.tsx)** — Built an interactive map in React and TypeScript to explore how proximity to wildfires relates to pollution burden and community vulnerability.
- **2022 · [SpaceX launch analysis](https://github.com/tonesgainz/Capstone-SpaceX/blob/main/MachineLearning_Prediction.ipynb)** — Used Python and scikit-learn to compare landing prediction models with cross-validation.
