Differece between MCP tool and resource:

Tool:
    Tools in MCP are actions the model can invoke — operations that perform tasks.

    Key characteristics:
        Model-controlled: The AI model decides when to call them.
        Automatically listed: They appear in the /tools endpoint.
        Autonomous invocation: The model can determine which tool to use and request missing parameters if necessary.

Resource:
    Lists of existing data.
    Static references or dynamic datasets.
    Items with structured identifiers (URIs).

    Key characteristics:
        Client-controlled: The AI model does not automatically call resources; the client application must manage access.
        Structured data: They provide structured information that can be used to inform the model’s decisions.
        Context management: They help manage the context window by providing only relevant data.

MCP Host [contains LLM model like Claude, contains the MCP Client where the connection between AI and outside world lives] 
-> MCP Server [External tool or service that provides the data, search results, etc]
-> Private APP APIs [self explanatory]