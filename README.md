# Serpward cloaking checker — MCP server

A remote [MCP](https://modelcontextprotocol.io) server that checks whether a web
page shows search engines something different from what it shows people
(cloaking). You ask your AI assistant; it answers with a verdict, a confidence
figure, what each way of opening the page was shown, and a link to screenshots.

Hosted by [Serpward](https://serpward.com). Nothing to install, nothing to run.

## Get a key

Open <https://serpward.com/mcp/>, enter an email address, and the key arrives by
email as one address to paste into your assistant. Free, three checks a day per
key. Keep the address to yourself: anyone who has it can spend your checks.

## Connect it

The address from the email already contains your key:

```
https://serpward.com/mcp/v1/YOUR-KEY
```

Add it in your assistant as a custom MCP server over streamable HTTP. For
clients that are configured with a file, the entry looks like this:

```json
{
  "mcpServers": {
    "serpward": {
      "type": "http",
      "url": "https://serpward.com/mcp/v1/YOUR-KEY"
    }
  }
}
```

Or keep the key out of the address and send it as a header instead. The
address is then the same for everyone and holds nothing secret, so it is safe
in a shared config, and the key stays out of server logs and browser history:

```json
{
  "mcpServers": {
    "serpward": {
      "type": "http",
      "url": "https://serpward.com/mcp/v1",
      "headers": {
        "Authorization": "Bearer YOUR-KEY"
      }
    }
  }
}
```

Both ways work the same. Without a key the server still answers `initialize`
and `tools/list`, so a client can see the tools before you have one; running a
check is what needs the key.

Then ask in plain words: *"check whether this page is cloaking:
example.com/offer"*.

## Tools

### `check_cloaking`

| Argument | Type | Required | Meaning |
|---|---|---|---|
| `url` | string | yes | The page to check. |

Runs a check and waits up to a minute for it to finish. If it finishes in time
you get the full result; if it does not, you get a check id to come back with.

### `check_result`

| Argument | Type | Required | Meaning |
|---|---|---|---|
| `id` | string | yes | The check id returned earlier. |

Returns the result of a check that was still running.

## What you get back

The same answer the public page gives:

- a verdict in one sentence, with a confidence figure;
- the reasons behind it, each named in words ("requests from Google's own
  network get a different response" is strong, "the text differs slightly" is
  weak);
- what each way of opening the page was shown;
- checks that could not be made — those are an outcome too, not silence;
- a link to the screenshots.

## What this check can and cannot see

Content served only to the real Googlebot's own IP addresses shows up
indirectly, through Google's own snippet: a probability, not proof. Nobody can
request a page from those addresses except Google itself.

The server reports observations — what each way of opening the page received.
It does not describe how those requests are made.

## Without an assistant

The same check runs by hand, without any key, at
<https://serpward.com/check/>.

## Limits and privacy

Three checks a day per key. The email address is used to send the key and
nothing else. A key can be issued once per day per address.

## Registry

Published in the official MCP registry as `com.serpward/cloaking-checker`.
`server.json` in this repository is the description that was published.
