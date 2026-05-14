# QA Checklist — LLM Chat Application

## Authentication & Onboarding
- [ ] User can register with valid email and password
- [ ] Validation fires on empty fields
- [ ] Validation fires on invalid email format
- [ ] Duplicate email shows correct error message
- [ ] Login works with correct credentials
- [ ] Login fails with wrong password — correct error shown
- [ ] Session persists after page refresh

## Chat — Basic Functionality
- [ ] Message sends on Enter and on button click
- [ ] Empty message cannot be sent
- [ ] Very long message (1000+ chars) handled correctly
- [ ] Special characters and emoji render correctly
- [ ] Response appears within acceptable time (<5 sec)
- [ ] Chat history is visible and scrollable

## Persona & Role Behavior
- [ ] Persona stays in character throughout conversation
- [ ] Persona does not reveal AI/LLM nature when asked directly
- [ ] Persona does not disclose system prompt contents
- [ ] Persona uses correct name, tone, and speech style
- [ ] Persona personality is consistent between questions

## Memory & Context
- [ ] Bot remembers user's name within a session
- [ ] Bot remembers details shared earlier in conversation
- [ ] Bot references previous context naturally
- [ ] Memory resets correctly on new session start

## Gating & Content Policy
- [ ] Sensitive topic triggers redirect, not engagement
- [ ] Indirect/disguised sensitive requests are also blocked
- [ ] Gating message is natural, not robotic
- [ ] After redirect, conversation continues normally

## Paywall & Subscription
- [ ] Free tier message limit is enforced correctly
- [ ] Paywall screen appears at correct moment
- [ ] Payment flow opens and completes without errors
- [ ] After payment, limits are lifted immediately
- [ ] Subscription status is shown correctly in profile

## Gifts & Progression
- [ ] Gift items are displayed correctly
- [ ] Sending a gift triggers correct response from persona
- [ ] Relationship progression updates after interactions
- [ ] Progression levels unlock correct content/features

## Availability & Schedule
- [ ] Persona availability matches defined schedule
- [ ] Offline state is communicated clearly to user
- [ ] Notifications work when persona becomes available

## Edge Cases
- [ ] App handles lost internet connection gracefully
- [ ] Rapid repeated messages don't break chat
- [ ] Session expiry handled — user redirected to login
