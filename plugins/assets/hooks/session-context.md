The assets plugin's sollertia-shared-assets MCP server reads and writes every Sollertia platform record, from the host
paths set through set_working_directory_tool to the sessions found through filter_sessions_tool. The slsa CLI refuses AI
agent calls to the commands these tools replace. When one of these tools is missing from your tool list, load it by name
through ToolSearch. The assets:working-directory skill is the entry point on a new host.
