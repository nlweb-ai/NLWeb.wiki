We wanted to share an update on the latest changes implemented in the past week, as well as share a bit more about a larger change we're in the process of making.

First, there is more in the [release notes](https://github.com/microsoft/NLWeb/blob/main/docs/release_notes/2025-06-01-release.md), but you'll find changes that include things like:

- The Gemini Developer API is now fixed
- We have added [Elasticsearch](https://github.com/microsoft/NLWeb/blob/main/docs/setup-elasticsearch.md) as a backend
- New [statistic visualization](https://github.com/microsoft/NLWeb/blob/main/docs/statistics_tool_documentation.md) using Data Commons, with which you can make interesting charts of the data through prompting. Try some of the example prompts to see what it can do!

The biggest change, however, is still to come, but you can see the groundwork for it in this release.  There is a new folder called 'refactored' where the code folder has been moved and updated to make it easier to add new providers as well as 'tools,' which we will call 'methods' going forward so they are not confused with other types of 'tools' (for example, MCP tools). With the architecture change, it will be much more simple to add, with fewer file changes needed.  We hope to cut over to this in the coming week or so.  Stay tuned!


