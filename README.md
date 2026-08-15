# Lantern Experiential MVP v0.11.1 — Production Experience Candidate Hotfix

v0.11 carries forward the approved v0.10.1 experience and adds the first real customer account/audio foundation.

## Account foundation
- Supabase Auth
- First name + verified email + country at account creation
- passwordless email one-time-code verification
- persistent session on the same browser/device via refresh token
- returning users can sign in with email + one-time code
- stable Supabase Auth user ID supports cross-device Saved, Recent, reflections, preferences and entitlements
- guest data is migrated into the verified account where practical
- old unverified email-only Alpha registration is disabled

## Audio experience
- Listen now uses OpenAI TTS rather than browser speech synthesis
- two narrator choices: Female / Male
- Lantern's Choice lets LIGHT recommend a narrator for the story
- narrator performance instructions are story/pathway sensitive
- Listen includes ambience by default, with an off switch
- Read is silent
- Read + Ambience uses the same story soundscape without narration
- five non-musical candidate soundscapes are bundled for Alpha: rain_glass, night_room, open_air, journey, quiet_fire
- long stories are chunked below the TTS request limit and the next chunk is prefetched while the current one plays

## Voice mapping
Default candidate mapping:
- Female -> `marin`
- Male -> `cedar`

These are *candidate assignments*, not a claim that OpenAI officially genders those built-in voices. Use the Admin voice audition before external Alpha and change the environment mappings if required.

## Required environment variables
- OPENAI_API_KEY
- OPENAI_LIGHT_MODEL=gpt-5-mini
- SUPABASE_URL
- SUPABASE_SECRET_KEY
- SUPABASE_PUBLISHABLE_KEY  <-- new in v0.11
- LANTERN_ADMIN_TOKEN

Optional overrides:
- OPENAI_TTS_MODEL=gpt-4o-mini-tts
- LANTERN_VOICE_FEMALE=marin
- LANTERN_VOICE_MALE=cedar

Read `DEPLOY-v0.11.md` before deployment.
