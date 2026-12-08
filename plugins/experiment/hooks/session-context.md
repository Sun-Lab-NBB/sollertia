The experiment plugin's sollertia-experiment MCP server covers acquisition PC hardware discovery, host readiness checks,
and post-acquisition session management through preprocess_session_tool, delete_session_tool, and migrate_animal_tool.
The sle CLI refuses AI agent calls to the commands these tools replace, and its acquisition sessions belong to the
experimenter at the rig. When one of these tools is missing from your tool list, load it by name through ToolSearch. The
experiment:pipeline skill is the entry point for this work.
