# NotebookLM MCP Commands Reference

This document contains all available commands for managing NotebookLM through Claude Code.

## Table of Contents
- [Notebooks](#notebooks)
- [Sources](#sources)
- [Queries](#queries)
- [Audio Overviews](#audio-overviews)

---

## Notebooks

### List All Notebooks
```
List all my NotebookLM notebooks
```

### Create a New Notebook
```
Create a new notebook titled "[Title]"
```

### Get Notebook Details
```
Show me details of the notebook "[Notebook Name]"
```

### Delete a Notebook
```
Delete the notebook "[Notebook Name]"
```

### Update Notebook Title
```
Rename the notebook "[Old Name]" to "[New Name]"
```

---

## Sources

### List Sources in a Notebook
```
List all sources in the notebook "[Notebook Name]"
```

### Add a Source (URL)
```
Add the URL "[URL]" as a source to the notebook "[Notebook Name]"
```

### Add a Source (File Upload)
```
Upload the file "[File Path]" to the notebook "[Notebook Name]"
```

### Add a Source (Text)
```
Add the following text as a source to "[Notebook Name]":
[Your text content here]
```

### Delete a Source
```
Remove the source "[Source Name]" from the notebook "[Notebook Name]"
```

### Get Source Details
```
Show me details of the source "[Source Name]" in "[Notebook Name]"
```

---

## Queries

### Ask a Question
```
Ask the notebook "[Notebook Name]": [Your question]
```

### Get Citations
```
Query the notebook "[Notebook Name]" about "[Topic]" and include citations
```

### Summarize Content
```
Summarize the key points from the notebook "[Notebook Name]"
```

### Compare Sources
```
Compare the sources about "[Topic]" in the notebook "[Notebook Name]"
```

---

## Audio Overviews

### Generate Audio Overview
```
Create an audio overview for the notebook "[Notebook Name]"
```

### Generate with Custom Settings
```
Generate an audio overview for "[Notebook Name]" with [male/female] voice and [brief/detailed] format
```

### Check Audio Overview Status
```
Check the status of the audio overview for "[Notebook Name]"
```

### Get Audio Overview Link
```
Get the download link for the audio overview of "[Notebook Name]"
```

---

## Workflow Examples

### Creating a Research Notebook
```
1. Create a new notebook titled "[Research Topic]"
2. Add these URLs as sources: [URL1], [URL2], [URL3]
3. Upload the file "[File Path]"
4. Generate a summary of all sources
```

### Analyzing Documents
```
1. List sources in "[Notebook Name]"
2. Ask: What are the main themes across all sources?
3. Create an audio overview for easy listening
```

### Syncing Knowledge Base
```
1. Check which notebooks exist in NotebookLM
2. Compare with my local knowledge base at "[Path]"
3. Upload any missing documents to the appropriate notebook
```

---

## Tips

- **Notebook names are case-sensitive** - Use exact names when referencing
- **Sources can be**: URLs, PDFs, TXT files, Google Docs, or pasted text
- **Audio overviews** take time to generate - check status if not immediately available
- **Queries work best** with specific questions rather than broad topics
- **Citations** help verify information and trace back to original sources

---

## Troubleshooting

### If a command doesn't work:
1. Verify the notebook name is spelled correctly
2. Check that the source URL is accessible
3. Ensure file paths are correct and files exist
4. Try restarting Claude Code if MCP server seems unresponsive

### Common Errors:
- `Notebook not found` - Check the exact name of your notebook
- `Source failed to load` - Verify the URL is public and accessible
- `Audio overview pending` - Wait a few minutes and check status again

---

*Last updated: March 2026*
*MCP Server: notebooklm-mcp*
