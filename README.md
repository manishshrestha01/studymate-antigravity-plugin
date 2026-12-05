# StudyMate for Google Antigravity

Connect Antigravity to StudyMate's public, read-only MCP server for Pokhara University BE Computer Engineering study materials.

StudyMate covers all eight semesters: notes, syllabi, lab sheets, board/final papers, internal/assessment questions, old questions, and the SGPA/CGPA calculator. The endpoint is hosted, requires no authentication, and never writes to your workspace.

## Install from GitHub

```bash
agy plugin install https://github.com/manishshrestha01/studymate-antigravity-plugin
agy plugin list
```

## Install locally

From this repository root, validate and install the plugin with the Antigravity CLI:

```bash
agy plugin validate --strict .
agy plugin install .
agy plugin list
```

The plugin connects to the hosted endpoint over Streamable HTTP. It requires no API key, account, local server process, or additional runtime dependency. Review the requested MCP tool permissions in Antigravity before use.

## Included tools

- `list_semesters_and_subjects` — list all eight semesters, subjects, course codes, credits, and StudyMate URLs.
- `search_materials` — search notes, past question papers, syllabi, presentations, and other indexed files.
- `get_material_content` — extract text from supported PDF and text files, or return a direct URL for other file types.
- `get_syllabus` — retrieve unit-wise syllabus content, topics, and teaching hours for a subject.
- `get_cgpa_tracker_info` — explain StudyMate's Pokhara University SGPA/CGPA calculator and tracker.

## Example prompts

- “List all eight semesters and show each subject's course code.”
- “Find Digital Logic past question papers for Semester 1.”
- “Show me the unit-wise syllabus for Data Communication.”

## Links

- MCP endpoint: <https://www.manishshrestha012.com.np/api/mcp>
- Documentation: <https://www.manishshrestha012.com.np/docs>
- Privacy: <https://www.manishshrestha012.com.np/privacy>
- Terms: <https://www.manishshrestha012.com.np/terms>
- Support: <mailto:contact@shresthamanish.info.np>
- Official MCP Registry: `np.com.manishshrestha012/studymate`
- Plugin repository: <https://github.com/manishshrestha01/studymate-antigravity-plugin>

## What it is

StudyMate is a free study platform built for Pokhara University Bachelor of Computer Engineering students. This plugin exposes its read-only MCP tools to Antigravity so the agent can search the same material the website serves.

## Marketplace submission

The package can be validated and installed locally before submission. Antigravity Marketplace publication is a separate partner-review process; a forum post by itself does not publish the plugin.
