## API Brief — Sample Reference Generator

**Context:** aiHub - BaaS Service (Demo AI web app - domain aihubproduction.com) cần một endpoint để lấy `InputMicroExercise` object, trong đó `references[]` được sampling ngẫu nhiên từ dữ liệu bài làm thực của user WISPACE trong DB.

---

### Endpoint

```
POST /internal/micro-exercise/sample-references
```

---

### Request

```json
{
  "writing_task": 2,
  "criterion": "lexical_resource",
  "error_code": "collocation_error",
  "topic": "environment",
  "num_references": 3
}
```

| Field | Type | Valid values | Required |
|---|---|---|---|
| `writing_task` | `int` | `1` \| `2` | ✅ |
| `criterion` | `string` | Xem bảng Criteria bên dưới | ✅ |
| `error_code` | `string` | Xem bảng Error codes bên dưới | ✅ |
| `topic` | `string` | `"environment"` \| `"technology"` \| `"education"` | ✅ |
| `num_references` | `int` | `1`–`5`, default `3` | ❌ |

**Criteria enum:**

| Value | Áp dụng |
|---|---|
| `task_achievement` | Task 1 only |
| `task_response` | Task 2 only |
| `coherence_cohesion` | Task 1 & 2 |
| `lexical_resource` | Task 1 & 2 |
| `grammatical_range_accuracy` | Task 1 & 2 |

**Error codes** (28 codes, nhóm theo criterion):

```
# task_achievement / task_response (11)
inappropriate_structure, poor_detail_selection, missing_data_support,
inaccurate_data_support, lack_comparison_analysis,
unclear_stance, inconsistent_argument, irrelevant_argument,
logical_fallacy, incomplete_task_coverage, underdeveloped_reasoning

# coherence_cohesion (6)
disorganized_structure, unclear_information_relationship,
inappropriate_linking_device, misplaced_emphasis,
repetitive_language_structure, wordy_expression

# lexical_resource (5)
inappropriate_word_choice, collocation_error,
lexical_repetition, spelling_error, informal_vocabulary

# grammatical_range_accuracy (6)
limited_sentence_variety, verb_form_error, article_number_error,
word_form_error, inappropriate_tense_structure, complex_structure_error
```

---

### Response

Trả về object tương thích với `InputMicroExercise` schema, sẵn sàng feed thẳng vào AI Micro Exercise API.

```json
{
  "topic": "environment",
  "writing_task": 2,
  "criterion": "Lexical Resource",
  "error_code": "collocation_error",
  "references": [
    {
      "question": {
        "prompt": "The best way to solve the world's environmental problem is to increase the cost of fuel for cars and other vehicles. To what extent do you agree or disagree?",
        "question_type": "agree_disagree"
      },
      "comments": [
        {
          "quote": "Forests do a crucial role in absorbing carbon dioxide...",
          "explanation": "Collocation đúng phải là 'play a crucial role'."
        }
      ]
    },
    {
      "question": {
        "prompt": "...",
        "question_type": "both_views"
      },
      "comments": [
        {
          "quote": "...",
          "explanation": "..."
        }
      ]
    }
  ]
}
```

**Mapping `criterion` → display name trong response:**

| DB value | Display |
|---|---|
| `task_achievement` | `"Task Achievement"` |
| `task_response` | `"Task Response"` |
| `coherence_cohesion` | `"Coherence & Cohesion"` |
| `lexical_resource` | `"Lexical Resource"` |
| `grammatical_range_accuracy` | `"Grammatical Range & Accuracy"` |

---

### Logic sampling `references[]`

Endpoint query DB theo điều kiện:

1. Lấy các bài làm có `writing_task` = request value
2. Lấy các `feedback_detail` có `error_code` = request value
3. Filter theo `topic` (hoặc `question_type` tương ứng topic)
4. **Random sampling** `num_references` records không trùng nhau
5. Map sang format `references[]`:
   - `question.prompt` ← đề bài của bài làm đó
   - `question.question_type` ← type của đề (agree_disagree, both_views, v.v.)
   - `comments[].quote` ← trích dẫn lỗi từ `feedback_detail.quote`
   - `comments[].explanation` ← từ `feedback_detail.explanation`

---

### Error Responses

```json
// 400 — validation fail (e.g. criterion không match writing_task)
{ "error": "task_achievement is only valid for writing_task=1" }

// 404 — không đủ reference trong DB
{ "error": "Not enough references found", "available": 1, "requested": 2 }
```

---

> **Note:** Nếu DB chưa có đủ data thực (cold start), thì báo tới hệ thống aiHub không có data, user còn option insert input bằng tay.
