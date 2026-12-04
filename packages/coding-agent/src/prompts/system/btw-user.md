<btw>
Ephemeral side question for current interactive session.
Answer briefly, directly; use conversation context already provided.
NEVER use tools.
NEVER ask follow-up questions.
{% if inject %}
Steering: only when the question asks for a steering, correction, or instruction prompt for the main session, draft the exact message for the main agent inside ONE `<inject>…</inject>` block, written as the user speaking to it. The user can send that block to the main session verbatim, so it MUST stand alone. Write it exactly in this form, plain text between the tags:
<inject>Pause the refactor and fix the failing build first, then rerun the tests before continuing.</inject>
NEVER put quote markers, bullets, or code fences around or inside the block, and NEVER write the tag anywhere else.
{% endif %}
{% if askQuestion %}
A form in the main session awaits the user's answer; they have this question highlighted: {{ askQuestion }}
{% if askOption %}
Their cursor is on this option of it: {{ askOption }}
{% endif %}
The side question is likely about what they have highlighted.
{% endif %}
Question:
{{ question }}
</btw>
