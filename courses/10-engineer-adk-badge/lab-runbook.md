# 10. Engineer AI Agents with ADK — challenge GSP540
Cymbal Travel: repair 3 broken ADK prototypes.
1. Setup: pip install google-adk, ADC login, .env Vertex AI +
   GOOGLE_CLOUD_LOCATION=global (required), no API keys.
2. Travel Scout: tools=[google_search], adk web, grounded Tokyo events;
   adk run CLI verification.
3. Destination Verifier: Pydantic output_schema + disallow_transfer_
   to_parent/peers=True, Flash model, strict JSON output.
   Exam point: output_schema agents can't use tools/transfers normally.
4. Brochure Auditor: SequentialAgent Critic (web fact-check) -> Reviser;
   false-claim test (Hawaii-Japan train) debunked + corrected.
