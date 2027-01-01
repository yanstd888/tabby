# SuperToken

[SuperToken](https://supertoken.id) provides prepaid AI API credits through an OpenAI-compatible endpoint, with no subscription.

## Chat Model

SuperToken provides an OpenAI-compatible chat API interface.

```ini
[model.chat.http]
kind = "openai/chat"
model_name = "st/GLM-5.3-Flash"  # Can be any model from the SuperToken model catalog at https://supertoken.id
api_endpoint = "https://api.supertoken.id/v1"
api_key = "your-api-key"
```

## Completion Model

SuperToken does not offer completion models (FIM) through their API.

## Embeddings Model

SuperToken does not offer embeddings models through their API.

## Supported Models

For a complete list of supported models, visit [SuperToken's model catalog](https://supertoken.id).
