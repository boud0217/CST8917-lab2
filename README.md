# Smart Image Analyzer

Azure Durable Functions project that analyzes images using parallel processing.

# Demo Link
[Demo Video](https://youtu.be/_uTivaDrQTE)

## Prerequisites

- Python 3.12
- Azure Functions Core Tools
- Azurite (Azure Storage Emulator)
- Microsoft Azure Storage Explorer

## Setup

1. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```

2. **Start Azurite:**
   ```bash
   azurite --silent --location . --debug ./__azurite_debug.log
   ```

3. **Create the blob container:**
   - Open Microsoft Azure Storage Explorer
   - Connect to Local Storage Emulator (Azurite)
   - Expand "Emulator & Attached" → "Storage Accounts" → "Emulator - Default Ports"
   - Right-click "Blob Containers" → "Create Blob Container"
   - Name it `images`

4. **Run the Function App:**
   ```bash
   func start
   ```

## Usage

### Upload an Image
Upload an image to the `images` container using Azure Storage Explorer or curl:

```bash
curl -X PUT -T your-image.jpg \
  -H "x-ms-blob-type: BlockBlob" \
  "http://127.0.0.1:10000/devstoreaccount1/images/your-image.jpg"
```

The function will automatically trigger and analyze the image.

### View Results
- Get all results: `GET http://localhost:7071/api/results`
- Get specific result: `GET http://localhost:7071/api/results/{id}`
- Limit results: `GET http://localhost:7071/api/results?limit=5`

Use the `test-function.http` file for testing endpoints.

## How It Works

1. Image uploaded to `images` container triggers blob function
2. Orchestrator runs 4 parallel analyses: colors, objects, text, metadata
3. Results combined into report
4. Report stored in Azure Table Storage
5. Query results via HTTP endpoint
