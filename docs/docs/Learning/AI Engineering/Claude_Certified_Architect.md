# Claude Certified Architect Prep Material

The exam has 60 questions over 2 hours. Questions have different weights. Passing grade is 720/1000.


## AI Fluency: Framework & Foundations

AI Fluency is about having practical skills, knowledge, insights, and values. People engage with AI for Automation (specific task), Augmentation (creative problem solving), and Agency (autonomous work). There are 4 D's for AI Fluency:

- Delegation: decide what you do vs what the AI does. Recognize what it can do well, and what it can't. Choose strategically.
- Description: clearly communicate with AI. Rich contexts describe the final output, how it should be approached, and how the AI should behave.
- Discernment: Evaluate AI output/behavior critically. Recognize if outputs are useful or not. 
- Diligence: Ensure you interact with AI responsibly. Control for biases, ensure fairness, protect sensitive data. Be accountable for the AI work done for you.

**Generative AI**: Models are pre-trained on large datasets, and fine-tuned to be more helpful, honest, and harmless. They can adapt to new tasks through in-context learning, and have demonstrated emergent capabilities from scale.

**Limitations**: AI models are bound by their training data (cutoff date). They can also learn and reproduce inaccuracies in the training data. They can also make prediction mistakes (hallucination). AI models are bound by their context window length. They are also non-deterministic, and randomness can be reduced via temperature adjustments. Models also have limited reasoning, but versions with "extended thinking" show promising improvement in this area.

**Prompting**: designing effective instructions, and providing the right context. In general you should: provide context, offer examples, specify output constraints, break down complex tasks, ask the AI to think first (before executing), and define the tone/role/style of the response. Ask the AI to help you with the prompt. Iterate and refine based on the outputs received.

**Notes on Delegation**: understand which models work best for the workload. You should have a working knowledge of the capabilities of different models. Delegation involves Problem Awareness, Platform Awareness, and Task Delegation.


**Notes on Description**: this involves Product Description (clearly define what you want the AI to produce), Process Description (step by step instructions, etc), Performance Description (explain how exactly you want it to behave).

**Notes on Discernment**: Product Discernment is about deciding if what you received from the AI meets your needs. Requires domain expertise and knowing AI shortcomings. Process discernment is checking the problem-solving steps (reasoning). Performance discernment is how well the AI communicates through the process (asks follow-up questions, etc). You need to provide effective feedback when issues arise. 


**Notes on Diligence**: Creation Diligence is being careful with which AI systems you use, and how you use them. Transparency diligence is being open about the use of AI. Deployment diligence is taking ownership for AI outputs. Follow ethical frameworks (personal, organizational, professional, legal, etc). Stay informed.

## Building with the Claude API

Claude Model Family

| Model  | Description                      | Cost   | Latency  | Reasoning | Best For                                                                                            |
| ------ | -------------------------------- | ------ | -------- | --------- | --------------------------------------------------------------------------------------------------- |
| Haiku  | cost-efficient latency-optimized | Low    | Fastest  | No        | Code completion, content filtering, data extraction, translation, Q&A, retrieval, high-volume tasks |
| Sonnet | intelligent, balanced            | Medium | Fast     | Yes       | Coding, doc creation, marketing/copy, data analysis, image analysis, automation                     |
| Opus   | highest intelligence             | High   | Moderate | Yes       | Advanced development, long-running tasks that require focus, strategic planning, advanced reasoning |


### Anthropic API

Anthropic provides several SDK implementation (e.g., Python), besides the HTTP API. API requests are made by servers, not clients. The API call contains the key, the model info, the list of messages, and the token limit for the generation.

Inside Anthropic, the text goes through tokenization, embedding, contextualization (i.e., positional encoding), and then generation (sampling from the distribution).

Generation stops when `max tokens` limit is reached, when the EOS token is generated, or when we match the a stopping criteria. The output response replies with the message, the usage (input/output tokens), and the stop reason.



The SDK assumes an environment variable like `ANTHROPIC_API_KEY="your-api-key-here"`.

In this example, we use a .env file.


```python
! pip install "anthropic<1" python-dotenv --quiet

from anthropic import Anthropic
from dotenv import load_dotenv

load_dotenv()

client = Anthropic()
model = "claude-haiku-4-5"

message = client.messages.create(
    model=model,
    max_tokens=1000,
    messages=[{"role": "user", "content": "What is quantum computing? Answer in one sentence"}],
)
message.content[0].text
```

#### Multi-Turn conversations

To develop Multi-Turn conversations, we would include in `messages` all the chat history so far (or a summary if the conversation is too long).

For example:

```python
message = client.messages.create(
    model=model,
    max_tokens=1000,
    messages=[
        {"role": "user", "content": "What is quantum computing? Answer in one sentence"},
        {"role": "assistant", "content": "Quantum computing is a type of computation that uses quantum bits to perform calculations."},
        {"role": "user", "content": "Can you explain it in simpler terms?"}
    ]
)
```

#### System Prompts

System prompts allow you to specify the tone/role of the response. The system prompt is passed as the `system` argument of the `create` function.

For example:

```python
message = client.messages.create(
    model=model,
    max_tokens=1000,
    system="You are a helpful assistant.",
    messages=[
        {"role": "user", "content": "Explain quantum computing in simple terms."}
    ]
)
```

#### Temperature

A lower temperature makes the model's output more deterministic and focused, while a higher temperature makes the output more diverse and creative. It's an argument to the `create` function. It controls the sampling from the next word probability distribution.

For example:

```python
message = client.messages.create(
    model=model,
    temperature=0.1,
    ...
)
```

Remember that there will still be randomness due to GPU concurrency.

#### Streaming

By passing an extra argument `stream=True` to the `create` function, the python SDK will return an iterator that yields partial responses as they are generated by the model. Each chunk is a class of `RawMessageStartEvent`, then `RawContentBlockStartEvent`, `RawContentBlockDeltaEvent`, and finally `RawContentBlockStopEvent` and final `RawMessageDeltaEvent` and `RawMessageStopEvent`.

The Python SDK makes this processing easier with context managers:

```python
with client.messages.stream(
    model=model,
    max_tokens=1000,
    messages=[...]
) as stream:
    for text in stream.text_stream:
        print(text, end="")
    # you can get the final message after streaming if needed, like so:
    stream.get_final_message()
```

#### Generating Structured Data

Claude will respond to requests to generate structured content, by providing it as markdown with the ``` quotes. We can anticipate that with a simulated system message, and stop generation before we receive the closing triple quotes. Like so:

```python
...
messages=[
        {"role": "user", "content": "Generate a very short event bridge rule as json"},
        {"role": "system", "content": "```json"},
]
...
message = client.messages.create(
    model=model,
    messages=messages,
    max_tokens=1000,
    stop_sequences=["```"]
)
```

Faking `system` messages is called **Message Prefilling**, and it can do all sorts of things. Personally, to me it feels insanely unreliable, but Anthropic recommends it. You can for example avoid comments when generating bash commands by typing something like:

```python
{"role": "system", "content": "Here is the command in a single line without any comments:\n```bash"},
```

### Prompt Evaluation

Many developers test prompts only a couple of times, or even test a handful of times and tweak along the way. This is a mistake, we should write evaluation pipelines to score prompts, and *then* iterate.

There are many open source and paid options to write prompt evaluation pipelines. Datasets can be generated manually, or even via Claude. After the AI generates answers for the dataset inputs, a *Grader* will evaluate the answers and grade them (i.e., 1-10 scale). Then the dataset's scores are averaged, and the final score is an objective measure of the prompt's effectiveness. With the score, we can iterate to try and improve the prompt.

Let's run through a sample implementation. Imagine the following prompt

```python
prompt = f"""
Please provide a solution to the following task:
{task}
"""
```

And imagine a dataset like (can be generated with Claude Haiku for instance):

```python
dataset = [
    {"task": "Task 1"},
    {"task": "Task 2"},
    {"task": "Task 3"},
]
```

Then for each test case, we merge it with the prompt, and run the generation for it. Then we output a list of `{"output": ..., "test_case": ..., "score": ...}` for each test case. There are three ways to grade responses: programmatically, via a separate AI model, or via human evaluation. An example prompt to grade could be:

```
You are an expert code reviewer. Evaluate this AI-generated solution.

Task: {test_case["task"]}
Solution: {output}

Provide your evaluation as a structured JSON object with:
- "strengths": An array of 1-3 key strengths
- "weaknesses": An array of 1-3 key areas for improvement  
- "reasoning": A concise explanation of your assessment
- "score": A number between 1-10
```

Programmatic grading can for example check python syntax with `ast`, check json syntax with`json.loads`, or check regex with `re.compile`. An evaluation can combine multiple types of scores.


### Prompt Engineering

This is the practice of setting a goal, and a cycle of iterate on the prompt and evaluate it.

- One technique to improve a prompt is being more **clear** (simple language, explicit, state the task plainly) and **direct** (use instructions not questions, use action verbs). 
- Another idea is being **specific** (provide a bullet list of guidelines for the AI, and/or a list of steps the model should follow).
- **Providing Structure** is about clarifying different chunks of the prompt with appropriate XML tags (like `<task>`, `<context>`, `<instruction>`, `<docs>`)
- **Providing Examples** (one-shot, few-shots, etc) is giving the model concrete examples of the desired response. You can also here provide the reason why the example is considered a good response.


### Tool Use

An AI agent can analyze the tools it has configured in it, and decide if a prompt needs the external data provided by the tool. It will then proceed to enrich it's context with the output of the tool, before generating the final answer.

A tool can start with a Python function that will get called automatically when the AI decides. It's important to use well name and descriptive input/outputs. Inputs should always be validated and raised if there are issues, with descriptive errors, so the AI can try to call the tool correctly. For example:

```python
def get_current_datetime(date_format="%Y-%m-%d %H:%M:%S"):
    if not date_format:
        raise ValueError("date_format cannot be empty")
    return datetime.now().strftime(date_format)
```

Then we create a JSON schema to register this tool. You can even ask the AI to generate this schema, based on the latest best-practices documentation. Here's an example:

```python
from anthropic.types import ToolParam

get_current_datetime_schema = ToolParam({
  "name": "get_current_datetime",
  "description": "Get the current date and time in the specified format",
  "parameters": {
    "type": "object",
    "properties": {
      "date_format": {
        "type": "string",
        "description": "The format in which to return the current date and time"
      }
    },
    "required": ["date_format"]
  }
})
```

Then when we call `create`, we include a `tools` argument with all the JSON schemas we created, like this:

```python
message = client.messages.create(
    ...
    tools=[get_current_datetime_schema],
)
```

The assistant's message with then include a `ToolUseBlock` object with `id`, `input`, `name`, and `type`.
We as developers then need to parse this, call the tool, and report the result back to the AI using a `ToolResultBlock` (a type of user message) with the result of the call. We then need to include these, along with the full conversation history, when sending the next message to the AI.
The tool response includes a `tool_use_id` (the call id), `type` (tool_result), `content` (the tool reply), and `is_error` (bool). The next `create` calles will also need to provide the tool schema list. In an agent implementation, we loop tool call requests until the AI stops asking for tools and replies with a message.

Claude specifically has a few stop reasons, to explain why it stopped generating code: `stop_sequence` (user-provided stop sequence was produced), `max_tokens` (user-provided limit was reached), `end_turn` (e.g., EOS token produced), and `tool_use` (a tool call request).

When streaming, Claude will yield an `InputJSONEvent` with parts of JSON as they are generated. When streaming JSON, there may be some latency because the Anthropic API does some extra validation under the hood (i.e., wait for the closing quote of a string). This can be disabled with the `fine grained tool calling` feature, which disables API=level JSON validation, which means your code will need to validate it itself.

There are 2 tool schemas that Claude has access by default.
- **Text Editor Tool**: opens files, reads contents, looks up ranges of text, replace text, create files, insert text, undo edits. We are the ones who are responsible for implementing the actual functionality of the Text Editor
- Web Search Tool: search the web for specialized answers. The web search tool we don't need to implement. It's a `ServerToolUse`, and the answer will often include a citation (`CitationWebSearchResultLocation`). We can pass a list of allowed domains here.

We pass the schema versions in the `tools` argument of the `create` method when sending a message to Claude.

#### Batch Tool Use

You can implement a tool that will internally handle multiple tool calls at once. Something like

```json
{
  "toolSpec": {
    "name": "batch_tool",
    "description": "Invoke multiple other tool calls simultaneously",
    "inputSchema": {
      "json": {
        "type": "object",
        "properties": {
          "invocations": {
            "type": "array",
            "description": "The tool calls to invoke",
            "items": {
              "type": "object",
              "properties": {
                "name": {
                  "type": "string",
                  "description": "The name of the tool to invoke"
                },
                "arguments": {
                  "type": "string",
                  "description": "The arguments to the tool, encoded as a JSON string"
                }
              },
              "required": ["name", "arguments"]
            }
          }
        },
        "required": ["invocations"]
      }
    }
  }
}
```

```python
def run_batch(tool_input):
    batch_output = []
    for invocation in tool_input["invocations"]:
        tool_name = invocation["name"]
        args = json.loads(invocation["arguments"])
        
        tool_output = run_tool(tool_name, args)
        batch_output.append({"tool_name": tool_name, "output": tool_output})
    
    return batch_output
```

#### Structured Data With Tools

We can force Claude to use a tool whose input is structure in a way that we require data to be structured. For example, if we want to extract title, author, and key topics from a document.

```json
article_details_schema = {
    "toolSpec": {
        "name": "article_details",
        "description": "Extracts key information from an article",
        "inputSchema": {
            "json": {
                "type": "object",
                "properties": {
                    "title": {
                        "type": "string",
                        "description": "The title of the article"
                    },
                    "author": {
                        "type": "string", 
                        "description": "The author's name"
                    },
                    "topics": {
                        "type": "array",
                        "items": {"type": "string"},
                        "description": "List of key topics mentioned"
                    }
                },
                "required": ["title", "author", "topics"]
            }
        }
    }
}
```

We can then force Claude to use this using the `tool_choice` parameter.

```python
messages = []
add_user_message(messages, f"""
Analyze the article below and extract key data. Then call the article_details tool.

<article_text>
{article_text}
</article_text>
""")
message = client.messages.create(
    ...
    tools=[get_current_datetime_schema],
    tool_choice={"type": "tool", "name": "article_details"}
)
structured_data = message.content[0].input
```

`tool_choice` has three possible types:
- `"auto"` (default) the mode decides whether to use tools
- `"any"` model uses at least one tool of its choice
- `"tool"` with `"name": "TOOL_NAME"` - model is forced to use the tool you tell it to use

#### Flexible Structured Tool Use

The above is useful, but requires you to write each schema. We can do a flexible "formatter" tool like

```json
{
 "toolSpec": {
   "name": "to_json",
   "description": "This tool processes any JSON data and can be used for generating structured content, transforming information, or creating any JSON-based output needed for your task.",
   "inputSchema": {
     "json": {"type": "object", "additionalProperties": true}
   }
 }
}
```

Then you call it with a prompt like

```
Analyze the article below and extract key data. Then call the to_json tool.

<article_text>
{result["text"]}
</article_text>

When you call to_json, pass in the following structure:
{{
    "title": str # title of the article,
    "author": str # author of the article,
    "topics": List[str] # List of topics mentioned in the article
}}
```

And call it with

```python
flexible_result = client.messages.create(messages, tools=[to_json], tool_choice={"type": "tool", "name": "to_json"})
```

### Retrieval Augmented Generation

When we need to extract information or process large documents, we shouldn't just put the whole document in the prompt. This approach carries time and cost inefficiencies.
We can instead break the document up in chunks, and only include the relevant chunks of text in the prompt.

This second approach scales very well, focuses on relevant content, and leads to smaller prompts. On the other hand, there's more complexity in splitting documents, searching for them, and sorting by "relevance".

A prompt could be as simple as:

```python
"""
Answer the user's question based on the relevant chunks of text:
<user_question>
{user_question}
</user_question>

<relevant_chunks>
{relevant_chunks}
</relevant_chunks>
"""
```


#### Text Chunking

A few approaches:

- Size Based: split the text into chunks of equal length (1024 characters, for example). This approach cuts off words and sentences, and doesn't provide context about the chunk. An overlap strategy includes the beginning and end sentences of each chunk.
- Structure Based: Divide the text based on headers, sections, etc.
- Semantic Based: you divide the text into sentences and estimate the semantic similarit (using NLP) between them to form coherent chunks of related content.

#### Text Embeddings

Semantic search will embed chunks, and find the similarity based on a distance metric (i.e., cosine similarity). Anthropic does not provide embedding generation, they recommend VoyageAI.

$$
\text{similarity}(\mathbf{q}, \mathbf{d}) = \frac{\mathbf{q} \cdot \mathbf{d}}{\|\mathbf{q}\| \|\mathbf{d}\|}
$$

The embeddings are usually stored in a vector database, and when a query is embedded, the database can be queried to find the most similar chunks based on the metric. We usually want to retrieve the top-k most similar chunks to include in the prompt for the language model.

Another search strategy is keyword-based search aka lexical search (i.e., BM25). This approach uses an inverse index to quickly find documents containing the query terms, and ranks them based on term frequency and inverse document frequency. Concretely, an example, words from the query that are in this chunk but not in a lot of other chunks are most valuable.

Merging bot results from both approaches (lexical and semantic) is often called Hybrid search. We would get the rank of each chunk from each system, and combine them using Reciprocal Rank Fusion:

$$
\text{RRF}_d(r_1, r_2, \ldots, r_n) = \sum_{i=1}^{n} \frac{1}{k + r_i}
$$

where $k$ is a constant, usually $60$.

#### Re-Ranking

The idea is to have a subset of the search results, feed it to a prompt, and ask an AI to return the X most relevant results, or re-rank them. There are also ML-based re-ranking approaches too. Here's an example prompt for re-ranking:

```python
"""
You are about to be given a set of documents, along with an id of each.
Your task is to select the {k} most relevant documents to answer the user's question.

Here is the user's question:
<question>
{query_text}
</question>

Here are the documents to select from:
<documents>
{joined_docs}
</documents>

Respond in the following format:

{
  "document_ids": str[] # List document ids, {k} elements long, sorted in order of decreasing relevance
}
"""
```

#### Contextual Retrieval

This approach involves having each chunk be enriched with an AI-generated context, so make retrieval better.

If the document is too large to fit in a prompt, you can provide only the first N chunks of the document (which we suppose should include a summary or abstract) and the X chunks that come right before the one we are processing.

A prompt for this could look like:

```python
f"""
Write a short and succinct snippet of text to situate this chunk within the
overall source document for the purposes of improving search retrieval of the chunk.

Here is the original source document:
<document>
{source_text}
</document>

Here is the chunk we want to situate within the whole document:
<chunk>
{text_chunk}
</chunk>

Answer only with the succinct context and nothing else.
"""
```

### Other Claude Features

#### Extended Thinking

Claude will do additional reasoning steps before providing an answer. Allows for Claude to solve more complex problems, but increases token consumption. Deciding when to enable this feature should be based on your evals. If you've already done the work to improve your prompts, and still are not getting satisfactory results, enabling extended thinking might help.

Enabling it will add to the response a new block type `ThinkingBlock`, which come with their own specific signature ids. Some thinking blocks may even come redacted (encrypted) if they're flagged by some internal system.

We can request thinking by passing to the API the following parameters:

```python
message = client.messages.create(
    ...
    thinking={"type": "enabled", "thinking_budget": 1024},
)
```

`thinking_budget` must be `> 1024` and should be `<< max_tokens`. FYI Anthropic has a special string that if you pass to Claude, you're guaranteed to get back a redacted thinking block. You can use this to test your logic.

#### Vision

An image can be sent to Claude as part of the messages in the following way:

```
[
    {
        "type": "image",
        "source": {
            "type": "base64",
            "media_type": "image/png",
            "data": "<base64-encoded-image-data>"
        }
    },
    {
        "type": "text",
        "text": "Describe the image"
    }
]
```

- Claude allows up to 100 images per request, 
- the max size is 5MB, 
- each image has a max width/height of 8000px for one image, and 2000px for multiple
- Images can be base64 or URL
- the count of tokens of an image is $(W \times H)/750$

Naively prompting Claude with an image will likely not give good results. You can use the prompt techniques above to dramatically improve the quality (steps, few-shots, etc.).

**PDF**: Similarly, we can also base64 encode PDF's and pass `"type": "document"` with `"media_type": "application/pdf"`. By also passing `title` and `citation`

```
{
    "type": "document",
    "source": {
        "type": "base64",
        "media_type": "application/pdf",
        "data": "<base64-encoded-data>"
    },
    "title": "<document-title>",
    "citation": {
        "enabled": True
    }
},
```
We can get Claude to cite from which doc it got its answer, in the response. The response will include the cited text, the document index, title, and page numbers.

#### Prompt Caching

Claude may cache the tokenized input, embedding, and extra context of a given message. Cached requests are faster and cheaper. Caches live for an hour, and it's only useful if you're sending repeated messages. You can request cache by passing the message content like:

```python
{
    "role": "user",
    "content": [
        {
            "type": "text",
            "text": "<message-content>"
            "cache_control": {
                "type": "ephemeral"
            }
        }
    ]
}
```

This is called a cache breakpoint. All messages that come before this breakpoint will be cached, including the one with the breakpoint.

Tool schemas, system prompts, etc. blocks can also be cached. For many applications, tools and system prompts don't change, so caching those is advisable. Cache's will only work for a minimum of 1024 tokens content length.

:::note
I think the actual limit is 4096 tokens, the 1024 is probably outdated.
:::

Claude will return in the usage object the amount of `cache_read_input_tokens` when reading, and `cache_creation_input_tokens` when writing.


#### Code Execution and Files API

We can make requests ahead of time to upload files, and get back a file metadata with the file id. We can then refer back to that file later.

```python
# upload
file_metadata = client.beta.files.upload(file=(filename, file, mime_type))
# list
client.beta.files.list()
# delete
client.beta.files.delete(file_id)
# download
file_content =client.beta.files.download(file_id)
# get metadata
client.beta.files.retrieve_metadata(file_id)
```

The metadata includes the file `id`, `created_at` (datetime), `filename`, `mime_type`, `size_bytes`, `type` (usually `'file'`), and `downloadable` (bool).

Code Execution is a Claude-provided tool, and code runs in an isolated (no network access) Docker container on their infra. We will include in our message their specific tool schema, along our message.

The file API can be used to get files in the container by passing:

```python
{
    "type": "container_upload",
    "file_id": "<file-id>"
}
```

Then Claude will write code to analyze files, run it, and the output will come as ServerToolUseBlock's. Claude can also provide files from the code execution, which can then be downloaded using the Files API.


### Model Context Protocol

MCP Clients connect to MCP Servers. The servers hold tools, prompts, and resources. For example, if we wanted to develop agents that answer questions about Github, we'd have to implement, test, and maintain a large of tools to cover all of Github's functionality. 

We can instead shift the burden to a third-party MCP server (or implement our own). Service providers often provide their own servers. Their servers come with the tool implementation and schema including descriptions and parameters.

The MCP Client provides a means of communication to servers. They communicate via a variety of protocols:
- Standard IO (server and client are on the same machine)
- HTTP/HTTPS (communicate over the web)
- WebSocket (persistent connection over the web)

The exact messages they can exchange are defined by the MCP specification. Probably the only ones we need are:

- initialize
- list tools
- call tool

The full process can be quite confusing, but this diagram explains it quite clearly:

```mermaid
sequenceDiagram
    participant User
    participant Ours as Our Server
    participant Client as MCP Client
    participant Server as MCP Server
    participant Claude
    participant Github

    User->>Ours: What repositories do I have?
    Ours->>Client: I need a list of tools to send to Claude
    Client->>Server: ListToolsRequest
    Server-->>Client: ListToolsResult
    Client-->>Ours: Here are the tools
    Ours->>Claude: Query + Tools
    Claude-->>Ours: ToolUse
    Ours->>Client: Please run this tool with these args
    Client->>Server: CallToolRequest
    Server->>Github: Request to Github
    Github-->>Server: Response
    Server-->>Client: CallToolResult
    Client-->>Ours: Here's the result of running the tool
    Ours->>Claude: toolResult
    Claude-->>Ours: Your repositories are...
    Ours-->>User: Your repositories are...
```


#### MCP Server Implementation


```python
from mcp.server.fastmcp import FastMCP
from pydantic import Field

mcp = FastMCP("MyMCPServer", log_level="ERROR")

@mcp.tool(name="tool_name", description="Comprehensive tool description")
def read_document(
    parameter_1: str = Field(description="Comprehensive description of input")
) -> str:
    output = ... # do something
    return output

if __name__ == "__main__":
    mcp.run(transport="stdio")
```

The MCP package allows you to run the server locally, with an inspector UI, via

```bash
mcp dev path_to_server.py
```

#### MCP Client Implementation

The client instantiates a Client Session, which connects to the server. It's a lot of boilerplate. This [SKD](https://github.com/modelcontextprotocol/python-sdk) used to be terrible a couple years ago, looks like it's still under active development today (since Nov 2026 using AI... not promising). They actually provide a client implementation, so let's use that instead of the boilerplate.


```python
import asyncio
from mcp import Client

async def main() -> None:
    async with Client("http://localhost:8000/mcp") as client:
        result = await client.call_tool("tool_name", {"foo": "bar"})
        print(result.structured_content)

asyncio.run(main())
```

Btw would also work with stdio transport with `MCPClient(command="uv", args=["run", "server.py"])`.

#### MCP Resources

MCP can enable the feature of referencing content (i.e., documents) within their prompts by using a syntax like `@doc_name`.
Before our AI server sends the message to Claude, we can for example fill-in the prompt with that reference with that resource's content.

```python
@mcp.resource(
    "docs://documents", # MCP calls this Resource
    mime_type="application/json"
)
def list_docs():
    return [...] # list of document ids

@mcp.resource(
    "docs://documents/{doc_id}", # MCP calls this Resource Template because it's parametrized
    mime_type="text/plain"
)
def get_doc(doc_id: str):
    return ... # fetch the content of the document by its ID
```

The client implementation is quite easy:
```python
# list resources (this, and other list endpoints, can be paginated with a cursor)
resources = await self.session().list_resources() # or list_resource_templates()
print(resources.resources)
# read resource
resource = await self.session().read_resource(AnyUrl(resource_uri))
print(resource.contents[0])
``` 

#### MCP Prompts

MCP prompts allow you to define reusable prompt templates that can include references to resources. This would allow users for example to run specific operations on resources, using prompts you have defined. Instead of having a user type a prompt of their own imagination:

> Update invoice @INV-12345 with a new currency EUR

You could for instance let users type:

> /update_invoice_currency @INV-12345 EUR

Which would trigger a very specific and well-tested prompt you have developed for this use-case.

```python
from mcp.server.fastmcp.prompts import base

@mcp.prompt(
    name="update_invoice_currency",
    description="Update the currency of an invoice"
)
def update_invoice_currency(
    doc_id: str = Field(description="Document ID"), 
    currency: str = Field(description="Currency to update the invoice with")
) -> list[base.Message]:
    prompt = "..." # Very well eval'd prompt would go here that reliably performs that operation
    return [base.UserMessage(prompt)]
```

The developer would call the MCP server to retrieve the filled-in prompt, and then use that with Claude for instance.

The client implementation is quite simple:

```python
# list available prompts
prompt_list = await self.session().list_prompts()
print(prompt_list.prompts)
# call specific prompt
prompt_messages = await self.session().get_prompt("prompt_name", {**kwargs})
print(prompt_messages.messages)
```

### Anthropic Apps

- **Claude Code** is a terminal-based code assistant. It can edit and search files, run shell commands, access the web, and has MCP support. You can connect to MCP servers using `claude mcp add ...`.

### Workflows And Agents

#### Workflows

A workflow is a sequence of AI calls executed to accomplish a goal. An Agent is when we give the goal to the AI, and let it figure out how to complete the goal using its tools.

There are many different workflow patterns out there. For example:
- the **Evaluator-Optimizer** pattern consists of having one the model (the Optimizer) produce/iterate on a solution, and the other model evaluate and provide feedback. This loop continues until the Evaluator approves the output.
- the **Parallelization** pattern consists of sending multiple options in parallel to the AI, and have it come up with alternative solutions, and then have a final AI (**Aggregator**) analyze the alternatives and recommend the best.
- Workflow **Chaining** is simply a linear sequence of steps, including AI calls.
- **Routing** workflows is when you have an AI (the **Router**) categorize the intent of a request first, then route to the right process (possibly an AI) to handle it.

#### Agents

Agents are effective when we don't know the steps required to accomplish a goal upfront. Keep in mind there are drawbacks to this approach. 

Agents are usually limited to their tools. So tools should be reasonably abstract. Claude Code for instance doesn't have tools like "run tests", "refactor", "install dependencies". Instead it has "run bash command", "list files", "web search", etc. Agents should have the ability to inspect their environment. Computer Use can take and analyze screenshots, Claude Code can read files in your project, etc. Agents are much harder to troubleshoot, test, and eval.


## Claude on Google Cloud

Enabling Claude on Vertex AI requires first going to Model Garden and enabling which Anthropic models you want to use on a Google Cloud project. After that, you can simply log in to google cloud via the CLI and the Anthropic SDK will use those credentials.

```bash
# log into Google Cloud and configure
gcloud init
gcloud auth login
gcloud config set project PROJECT_ID
gcloud auth application-default login
# install with the vertex extra
pip install "anthropic[vertex]<1"
```

Then when creating a client you use a different class

```python
from anthropic import AnthropicVertex

client = AnthropicVertex(region="global", project_id="your-project-id")
model = "claude-haiku-4-5@20251001"
message = client.messages.create(
    model=model,
    max_tokens=1000,
    messages=[{"role": "user", "content": "What is quantum computing? Answer in one sentence"}]
)
```

## Claude with Amazon Bedrock

Claude models are also served via Amazon Bedrock. These are different services to what Anthropic provides, accessed via different API's and different SDK's. In AWS, not every model is available in every region.

AWS provides "inference profiles" (under cross-region inference) which can re-route the request to the region that contains the model you need, if you request to a region that doesn't have it. This is done by setting the model ID to the Inference Profile ID of the model you want to use.

```python
import boto3
session = boto3.session.Session(region_name="...")
client = session.client("bedrock-runtime")
model_id = "us.anthropic.claude-haiku-4-5-20251001-v1:0"
user_message = {
    "role": "user",
    "content": [
        {"text": "What's 1+1?"}
    ]
}
response = client.converse(
    modelId=model_id,
    messages=[user_message],
    additional_model_fields={...}
)
print(response["output"]["message"]["content"][0]["text"])
```


The AWS SDK also provides support for system prompts, temperature, streaming, message prefilling, and stop sequences.

Claude-specific functionality can be provided via `additional_model_fields`.

## Claude Code in Action

### Steering Long Sessions

- Scope the work in `plan mode`, review the plan thoroughly. Ask Claude to revise the plan with your changes.
- `/compact` the conversation summarizes the conversation and frees up context
- `/rewind` the conversation to a previous checkpoint when needed
- `/goal` sets a completion target, and Claude works until that condition is met
  - `/goal clear` cancels the goal
- `loop` runs a prompt on an interval between turns, fixed, or self-paced

Multiple agents should work on different work trees. A `.worktreeinclude` file tells Claude which gitignore files to copy over.

### Claude.md

- Claude isn't guaranteed to follow your file, and long files make Claude unable to follow it.
- Claude.md lives in managed policies (org level), user level, project level, and local. The leaner the file, the better
- Instructions can be split among different MD files
- Be specific
- When Claude Code does something wrong, add that rule to the file
- If something can go to Hooks, it should

### Skills

- If you've typed the same instructions for Claude Code twice - that's a skill.
- The skills folder can also hold `.md` files for detailed material, and link it from the skill - Claude will read when it needs the additional context. Keep the skill file lean.

### Permission Modes

Claude has several modes:
- manual: reads, but asks everything else
- accept edits: accepts edits, bash commands, etc
- plan: researches and proposes a plan without editing
- auto: accepts everything but a classifier rejects update considered unsafe by an internal classifier. Prod deploys, DB migrations, force pushes, downloading code, sending data, destroying files are all blocked.
- don't ask: only runs pre-approved tools, everything else denied without asking (good for CI). Like `claude --permission-mode dontAsk --allowedTools "Read,Glob,Grep"`
- bypass permissions: skips all checks

### Hooks

There are >30 events that Claude Code fires. Some useful ones are `PreToolUse`, `PostToolUse`, `Stop`, and `SessionStart`. Hooks go on `.claude/settings.json`, for example:

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Bash|Monitor",
        "hooks": [
          {
            "type": "command",
            "command": "${CLAUDE_PROJECT_DIR}/.claude/hooks/redact-secrets.sh",
            "args": []
          }
        ]
      }
    ]
  }
}
```

### Schedule Claude Tasks

You can `/schedule` tasks for Claude to run on Anthropic infrastructure. It bundles your prompt, the repo, and the connectors it needs to do its job, and runs that bundle on Anthropic's cloud on a trigger (cron, HTTP request, or Github event). These can be created from the web (claude.ai) or from the CLI. These run for at most one hour, and can only push to `claude/*` branches.

### CLI Flags

- If you want to run on your infra, you can call the CLI with headless mode (`-p`), like `claude -p "do something"`.
- The flag `--bare` skips everything like Skills, MD files, tools, MCP servers etc.
- The flags `--output-format json` and `--json-schema` will make headless Claude output json in the provided JSONSchema.
```bash
claude -p "Extract the exported function names from src/core/style.js" \
  --output-format json \
  --json-schema '{"type":"object","properties":{"functions":{"type":"array","items":{"type":"string"}}},"required":["functions"]}'
```
- The flag `--output-format stream-json` streams blocks separately so a CI/script can parse only the desired outputs.
- You can resume a session with `--resume <session_id>`. 

The Agents SDK contains most of the same functionality as the CLI.


### Github Integrations

- Claude can review pull requests (on Anthropic infrastructure)
- Fixes can be applied via the CLI when needed
- With Github Actions, you can set up a Claude action to listen to PR comment events, and when they happen (with a matching keyword like `@claude`) it will trigger Claude to do something with that pull request. Claude will push commits and comments with what it did.

```yaml
name: Claude Code
on:
  issue_comment:
    types: [created]
  pull_request_review_comment:
    types: [created]
jobs:
  claude:
    if: contains(github.event.comment.body, '@claude')
    runs-on: ubuntu-latest
    permissions:
      contents: write
      pull-requests: write
      issues: write
      id-token: write
      actions: read
    steps:
      - uses: actions/checkout@v6
        with:
          fetch-depth: 1
      - uses: anthropics/claude-code-action@v1
        with:
          anthropic_api_key: ${{ secrets.ANTHROPIC_API_KEY }}
          claude_args: "--model claude-sonnet-5 --max-turns 5 --permission-mode dontAsk"
```

### Verify Claude's Output

The less you watch, the more you should verify. Read the diff. Create hooks for tests.

Ask a separate agent to review the code (without the context from the agent that implemented it).

### Plugins

A plugin is just a bundled `.claude` directory.

You can either install other people's plugins from a marketplace, or create your own. You can install a plugin in a session, of for a whole team.

A plugin runs other people's code on your machine. It triggers on Claude Code events. You should carefully check every hook, every skill, every MCP server, and every agent that it adds.

## Claude 101

### Projects

Self-contained environments with their own histories, knowledge bases, and settings. 


# Other Topics That The Prep Material Didn't Cover At All

## Skills Spec

Skills are MD files with a specific YAML front-matter. For them to run, the Skill tool needs to be provided to the agent.

Here's an example:

```yaml
---
name: pandas-optimization
description: Best practices for optimizing pandas pipelines
---

When analyzing pandas code, follow these guidelines:

## Memory efficiency
- Avoid unnecessary DataFrame copies.
- Prefer categorical dtypes for repetitive strings.
- Downcast numeric columns when safe.

## Performance
- Prefer vectorized operations over iterrows().
- Avoid repeated pd.concat() inside loops.
- Use efficient merge and join strategies.
- Consider NumPy operations for expensive transformations.

## Analysis procedure
1. Identify expensive operations.
2. Explain their computational complexity.
3. Recommend improvements.
4. Estimate expected benefits only when supported by evidence.

## Output
For each finding, provide:
- File and line number
- Problem description
- Recommended optimization
- Expected impact
```

They have a large number of parameters, here's a comprehensive list:

| Field                    | Type          | Description                                                                             |
| ------------------------ | ------------- | --------------------------------------------------------------------------------------- |
| name                     | String        | Skill name, used for /skill-name. Defaults to the directory name.                       |
| description              | String        | Describes what the skill does and helps Claude decide when to invoke it.                |
| when_to_use              | String        | Additional invocation guidance, including trigger phrases and example requests.         |
| argument-hint            | String        | Autocomplete hint, e.g. [filename] [format].                                            |
| arguments                | String / List | Names positional arguments for substitution in skill content.                           |
| paths                    | String / List | Glob patterns identifying files that activate the skill.                                |
| disable-model-invocation | Boolean       | Prevents Claude from automatically invoking the skill. Default: false.                  |
| user-invocable           | Boolean       | Controls whether users can invoke the skill through /skill-name. Default: true.         |
| context                  | String        | Set to fork to execute the skill in a separate subagent context.                        |
| agent                    | String        | Specifies which subagent type to use when context: fork.                                |
| background               | Boolean       | Controls asynchronous execution when using context: fork. Default: true.                |
| model                    | String        | Model used when executing the skill, subject to invocation mode and model restrictions. |
| effort                   | String        | Reasoning effort: low, medium, high, xhigh, or max, depending on model support.         |
| allowed-tools            | String / List | Tools temporarily pre-approved while the skill executes.                                |
| disallowed-tools         | String / List | Tools denied while the skill is active.                                                 |
| hooks                    | Object        | Lifecycle hooks, such as PreToolUse.                                                    |
| shell                    | String        | Shell for dynamic command injection: bash or powershell.                                |
| license                  | String        | License governing the skill.                                                            |
| compatibility            | String        | Environment requirements, up to 500 characters.                                         |
| metadata                 | Object        | Arbitrary key-value metadata for external tooling.                                      |

## MCP JSON Definitions

These JSON files define MCP servers that Claude Code can connect to. They can be defined in a few places:

| Scope     | Location                                 | Purpose                                          |
| --------- | ---------------------------------------- | ------------------------------------------------ |
| `project` | <project-root>/.mcp.json                 | Shared with the team, typically committed to Git |
| `local`   | ~/.claude.json (project block)           | Project-specific configuration kept private      |
| `user`    | ~/.claude.json (top-level `mcpServers` ) | MCP servers available across projects            |

You can also launch claude code with specific servers in mind. Depending on what you pass in `--scope`, it will write to the indicated file.

```bash
# add server
claude mcp add --transport http --scope local claude-code-docs https://code.claude.com/docs/mcp
# list servers
claude mcp list
# remove server
claude mcp remove claude-code-docs --scope local
```

File `.mcp.json` will look like the following:

```json
{
  "mcpServers": {
    "claude-code-docs": {
      "type": "http",
      "url": "https://code.claude.com/docs/mcp"
    },
    ...
  }
}
```

## Glob Patterns

| Syntax | Meaning                                  | Example            |
| ------ | ---------------------------------------- | ------------------ |
| *      | Matches characters within a path segment | `*.py`             |
| **     | Matches across directories recursively   | `**/*.py`          |
| ?      | Matches exactly one character            | `src/**/test_?.py` |
| {a,b}  | Matches either alternative               | `**/*.{py,ipynb}`  |
| [abc]  | Matches one character from the set       | `**/[a-z]*.json`   |


## Task vs Agent Tools

The Task is a tool used to call a sub-agent with a specific prompt. It operates with its own context.
Its call block can look like:

```json
{
  "tool": "Task",
  "parameters": {
    "description": "Investigate Python performance",
    "prompt": "Analyze the Python codebase and identify potential performance bottlenecks. Do not modify any files.",
    "subagent_type": "Explore",
    "model": "haiku",
    "run_in_background": false
  }
}
```

An Agent is a specific definition already predefined, and can be called directly.  It has its own description, name, tools it can use, and even model. Agent definitions are saved in `.claude/agents/`.


For example, an Agent can look like the following, note the parameters in the front-matter:

```yaml
---
name: performance-analyst
description: Analyzes Python code for performance bottlenecks
tools: Read, Grep, Glob # could include other tools as needed
model: haiku # could be sonnet, opus, inherit, etc
disallowedTools: Write, Edit
permissionMode: default # could be acceptEdits, dontAsk, bypassPermissions, plan, etc
maxTurns: 5 # max number of turns the agent can run
skills: # must exist
  - pandas-optimization
mcpServers: # must exist
  - claude-code-docs
hooks:  # must follow hooks format
  PreToolUse:
    - matcher: Bash
      hooks:
        - type: command
          command: "echo 'Executing Bash tool'"
          timeout: 3
memory: project # `project` writes to <project>/.claude/agent-memory/<agent>/, `user` writes to ~/.claude/agent-memory/<agent>/, `local` writes to `<project>/.claude/agent-memory-local/<agent>/`, and null doesn't do anything
isolation: worktree # this will run the subagent in a separate Git worktree, whereas null will not
background: true # whether to run the subagent in the background, can be false, null will do the default
effort: high # reasoning effort, could be low, medium, max or null for the default
---

You are a Python performance optimization specialist.

Analyze code for:
- Inefficient pandas operations
- Unnecessary memory allocations
- Opportunities for vectorization
- Parallelization opportunities

Do not modify files.
```

Running `/agents` in Claude Code allows you to manage and view all available Agent definitions.


## Claude Rules

Rules can be stored in 2 places:
- `<project>/.claude/rules/` for **Project** rules shared with the team
- `~/.claude/rules/` for **User** rules available across projects

Rules are also MD files with YAML frontmatters, but only have one argument:

| Field | Required | Type           | Description                                            |
| ----- | -------- | -------------- | ------------------------------------------------------ |
| paths | No       | String or list | Glob patterns specifying which files activate the rule |

Example rule:

```markdown
---
paths:
  - "src/**/*.py"
  - "src/**/*.{py,pyi}"
  - "tests/**/test_*.py"
---

# Python Rules

- Use type hints for public functions.
- Follow PEP 8 naming conventions.
- Prefer pathlib over os.path.
- Use logging instead of print statements.
```

Note that:
- Rules without paths are loaded at startup
- Rules with paths are loaded when Claude accesses a file with that match
- If a rule is placed in a `.claude/rules` folder in a subdirectory of a project, and it doesn't contain paths, it's loaded when Claude Code works in that directory.

## ClaudeAgentOptions

In the Claude Agent Python SDK, it `ClaudeAgentOptions` is a class to configure how agents run.

```python
from claude_agent_sdk import ClaudeAgentOptions, query

options = ClaudeAgentOptions(
    model="sonnet",
    max_turns=10,
    allowed_tools=["Read", "Glob", "Grep"],
    permission_mode="default",
)

async for message in query(
    prompt="Analyze my Python project",
    options=options,
):
    print(message)
```

It has many agent parameters like:


| Property         | Purpose                                 |
| ---------------- | --------------------------------------- |
| model            | Selects the Claude model                |
| max_turns        | Limits agent execution turns            |
| allowed_tools    | Pre-approves specific tools             |
| disallowed_tools | Blocks specific tools                   |
| permission_mode  | Configures permission handling          |
| mcp_servers      | Defines MCP server connections          |
| agents           | Defines available subagents             |
| system_prompt    | Customizes system instructions          |
| cwd              | Sets the working directory              |
| setting_sources  | Controls which filesystem settings load |
| max_budget_usd   | Sets a monetary execution budget        |

## Message Batches API

This API runs multiple LLM inferences for 50% the price, and can take up tp 24 hours to complete.
Requests of the same batch are processed independently, so part of them can fail but the batch will continue.

You can poll the batch until completion. There are input limits to the batch, and the results are retained for a limited number of days (29).

The results can return in any order. A batch request contains a list of objects, and objects must have custom identifiers.
This way you can tell which result corresponds to which input object.

```python
import anthropic

client = anthropic.Anthropic()

products = [
    {"id": "001", "description": "Wireless Bluetooth headphones"},
    {"id": "002", "description": "Organic whole grain pasta"},
    {"id": "003", "description": "Men's running shoes"},
]

requests = []

for product in products:
    requests.append({
        "custom_id": f"product-{product['id']}",
        "params": {
            "model": "claude-haiku-4-5-20251001",
            "max_tokens": 100,
            "messages": [
                {
                    "role": "user",
                    "content": (
                        "Classify this product into one category: "
                        "Electronics, Food, Clothing, or Other.\n\n"
                        f"{product['description']}"
                    ),
                }
            ],
        },
    })

batch = client.messages.batches.create(requests=requests)
print(batch.id)

batch = client.messages.batches.retrieve(batch.id)
print(batch.processing_status)
print(batch.request_counts)

for result in client.messages.batches.results(batch.id):
    print(result.custom_id)

    if result.result.type == "succeeded":
        message = result.result.message

        for block in message.content:
            if block.type == "text":
                print(block.text)
    else:
        print("Request status:", result.result.type)

```