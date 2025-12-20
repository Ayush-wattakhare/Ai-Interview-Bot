# Cohere API Migration - Generate to Chat

## Issue
The Cohere `generate` API was deprecated and removed on September 15, 2025. All calls to `co.generate()` needed to be migrated to `co.chat()`.

## Changes Made

### API Method Migration
All instances of `co.generate()` have been replaced with `co.chat()` throughout `app.py`.

### Parameter Changes
1. **`prompt` → `message`**: The parameter name changed from `prompt` to `message`
2. **Response access**: Changed from `response.generations[0].text` to `response.text`

### Functions Updated

#### 1. `generate_initial_questions()` (Line 360)
```python
# Before
response = co.generate(
    model="command-r-plus",
    prompt=prompt,
    temperature=0.7,
    max_tokens=2000
)
script = response.generations[0].text

# After
response = co.chat(
    model="command-r-plus",
    message=prompt,
    temperature=0.7,
    max_tokens=2000
)
script = response.text
```

#### 2. `generate_dynamic_follow_up()` (Line 547)
```python
# Before
response = co.generate(
    model="command-r-plus",
    prompt=prompt,
    max_tokens=200,
    temperature=0.7
)
follow_up = response.generations[0].text.strip()

# After
response = co.chat(
    model="command-r-plus",
    message=prompt,
    max_tokens=200,
    temperature=0.7
)
follow_up = response.text.strip()
```

#### 3. `generate_encouragement_prompt()` (Line 580)
```python
# Before
response = co.generate(
    model="command-r-plus",
    prompt=prompt,
    max_tokens=300,
    temperature=0.7
)
encouragement = response.generations[0].text.strip()

# After
response = co.chat(
    model="command-r-plus",
    message=prompt,
    max_tokens=300,
    temperature=0.7
)
encouragement = response.text.strip()
```

#### 4. `analyze_visual_response()` (Line 640)
```python
# Before
response = co.generate(
    model="command-r-plus",
    prompt=prompt,
    max_tokens=200,
    temperature=0.7
)
feedback = response.generations[0].text.strip()

# After
response = co.chat(
    model="command-r-plus",
    message=prompt,
    max_tokens=200,
    temperature=0.7
)
feedback = response.text.strip()
```

#### 5. `evaluate_response()` (Line 680)
```python
# Before
response = co.generate(
    model="command-r-plus",
    prompt=rating_prompt,
    max_tokens=100,
    temperature=0.3
)
rating_text = response.generations[0].text.strip()

# After
response = co.chat(
    model="command-r-plus",
    message=rating_prompt,
    max_tokens=100,
    temperature=0.3
)
rating_text = response.text.strip()
```

#### 6. `generate_interview_report()` - Report Generation (Line 758)
```python
# Before
response = co.generate(
    model="command-r-plus",
    prompt=report_prompt,
    max_tokens=2000,
    temperature=0.7
)
report = response.generations[0].text.strip()

# After
response = co.chat(
    model="command-r-plus",
    message=report_prompt,
    max_tokens=2000,
    temperature=0.7
)
report = response.text.strip()
```

#### 7. `generate_interview_report()` - Voice Feedback (Line 784)
```python
# Before
voice_response = co.generate(
    model="command-r-plus",
    prompt=voice_feedback_prompt,
    max_tokens=300,
    temperature=0.7
)
voice_feedback = voice_response.generations[0].text.strip()

# After
voice_response = co.chat(
    model="command-r-plus",
    message=voice_feedback_prompt,
    max_tokens=300,
    temperature=0.7
)
voice_feedback = voice_response.text.strip()
```

### Additional Fixes
- Fixed variable name bug: `report_content` → `report` (Line 800)
- Maintained consistent temperature values across all API calls

## Testing
After migration, test the following features:
1. ✅ Interview question generation
2. ✅ Dynamic follow-up questions
3. ✅ Encouragement prompts
4. ✅ Visual response analysis
5. ✅ Response evaluation/rating
6. ✅ Interview report generation
7. ✅ Voice feedback generation

## Reference
- Migration Guide: https://docs.cohere.com/docs/migrating-from-cogenerate-to-cochat
- Chat API Documentation: https://docs.cohere.com/docs/chat-api

## Status
✅ Migration Complete - All `co.generate()` calls have been successfully migrated to `co.chat()`
