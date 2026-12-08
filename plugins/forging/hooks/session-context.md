The forging plugin's sollertia-forgery MCP server runs all Sollertia processing and forging work: prepare_batch_tool,
then execute_jobs_tool, monitored through get_processing_status_tool. The slf CLI refuses AI agent calls to the commands
these tools replace. When one of these tools is missing from your tool list, load it by name through ToolSearch. The
forging:pipeline skill is the entry point for this work.
