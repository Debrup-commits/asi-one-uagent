# ASI:One uAgent Render Deployment Guide

This guide walks you through deploying your ASI:One uAgent to Render and connecting it to Agentverse.

## Prerequisites

1. **ASI API Key**: Get your API key from [ASI:One](https://asi1.ai)
2. **GitHub Account**: For repository hosting
3. **Render Account**: Sign up at [render.com](https://render.com)

## Step 1: Push to GitHub

### 1.1 Create GitHub Repository

1. Go to [GitHub](https://github.com) and create a new repository
2. Name it `asi-one-uagent` (or any name you prefer)
3. Make it **public** (required for free Render deployment)
4. **Don't** initialize with README, .gitignore, or license

### 1.2 Push Your Code

```bash
# Add your GitHub repository as remote
git remote add origin https://github.com/YOUR_USERNAME/asi-one-uagent.git

# Push to GitHub
git branch -M main
git push -u origin main
```

Replace `YOUR_USERNAME` with your actual GitHub username.

## Step 2: Deploy to Render

### 2.1 Sign Up for Render

1. Go to [render.com](https://render.com)
2. Sign up with your GitHub account
3. Verify your email address

### 2.2 Create Background Worker Service

1. In the Render Dashboard, click **+ New**
2. Select **Background Worker**
3. Connect your GitHub account if not already connected
4. Select your `asi-one-uagent` repository
5. Click **Connect**

### 2.3 Configure the Service

Fill in the following details:

- **Name**: `asi-one-uagent` (or any name you prefer)
- **Environment**: `Python 3`
- **Build Command**: `pip install -r requirements.txt`
- **Start Command**: `python app.py`
- **Plan**: `Free` (for testing)

### 2.4 Add Environment Variables

Click **Advanced** and add:

- **Key**: `ASI_API_KEY`
- **Value**: Your ASI API key (starts with `sk-`)

### 2.5 Deploy

1. Click **Create Background Worker**
2. Wait for the deployment to complete
3. Monitor the logs for any errors

## Step 3: Connect to Agentverse

### 3.1 Get Agent Inspector Link

1. In Render logs, look for a line like:
   ```
   INFO: [ASI-One-Agent]: Agent inspector available at https://agentverse.ai/inspect/?uri=...
   ```
2. Copy the full URL

### 3.2 Connect to Agentverse

1. Open the Agent Inspector link in your browser
2. Follow the connection process
3. Create a mailbox for your agent
4. Your agent will appear under "Local Agents"

### 3.3 Test Your Agent

1. Go to [Agentverse](https://agentverse.ai)
2. Find your agent under "Local Agents"
3. Start a chat session
4. Test with messages like:
   - "Hello! What is ASI:One?"
   - "How do I build an AI agent?"

## Step 4: Monitor and Maintain

### 4.1 Monitor Logs

- Check Render logs regularly for errors
- Monitor ASI API usage and credits
- Watch for any connection issues

### 4.2 Update Your Agent

1. Make changes to your code
2. Commit and push to GitHub
3. Render will automatically redeploy

### 4.3 Troubleshooting

**Common Issues:**

- **Build Failures**: Check `requirements.txt` for missing dependencies
- **Runtime Errors**: Verify `ASI_API_KEY` is set correctly
- **No Responses**: Check ASI API key validity and credits
- **Connection Issues**: Ensure agent is properly connected to Agentverse

## Step 5: Production Considerations

### 5.1 Upgrade Plan

- Consider upgrading to a paid Render plan for production
- Monitor usage and performance
- Set up proper logging and monitoring

### 5.2 Security

- Never commit API keys to Git
- Use environment variables for all secrets
- Regularly rotate API keys

### 5.3 Scaling

- Monitor agent performance
- Consider multiple agent instances
- Implement proper error handling and retries

## Useful Links

- [Render Documentation](https://render.com/docs)
- [Agentverse Documentation](https://agentverse.ai/docs)
- [ASI:One API Documentation](https://api.asi1.ai/docs)
- [Fetch.ai Innovation Lab](https://innovationlab.fetch.ai)

## Support

If you encounter issues:

1. Check the troubleshooting section above
2. Review Render logs for specific errors
3. Verify your ASI API key and credits
4. Ensure all dependencies are correctly specified

## Next Steps

After successful deployment:

1. **Test thoroughly** with various message types
2. **Monitor performance** and usage
3. **Consider enhancements** like memory, context, and tools
4. **Integrate with frontend** applications
5. **Scale as needed** for production use

Your ASI:One uAgent is now ready for production use on Agentverse!
