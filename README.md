# Document Vault

**Document Vault** makes it easy for your AI assistant (like Claude) to manage your business files.  
Think of it as a secure filing cabinet that Claude can open when you ask.  

With Document Vault, you can:  
- Store tenancy agreements, property photos, and contracts in one place  
- Search across your files quickly (e.g. “find the lease for 22 High Street”)  
- Move or rename documents without digging through folders  
- Create new files or folders on the fly  
- Get a summary of what’s inside your property folder (e.g. number of photos, file sizes)  

---

## Who is this for?
- **Estate Agents** → manage property documents, contracts, and photos effortlessly  
- **Small Businesses** → keep invoices, receipts, and agreements organised  
- **Solo Entrepreneurs** → avoid wasting time searching for files across your laptop  

---

## How it works
Once Document Vault is connected, you can simply ask Claude things like:  
- “Find the floorplan for Flat 4B”  
- “Show me all documents in my tenancy folder”  
- “Create a new folder called *October Viewings*”  
- “Move the contract for 12 Park Lane into the *Signed Deals* folder”  

No technical setup is needed — it works like a plugin for Claude Desktop.  

---

## Quick Setup (Claude Desktop)
1. Decide which folder(s) on your computer you want Claude to access (for example: a *Property Docs* folder).  
2. Add Document Vault to your Claude Desktop settings file:  

   - **Mac:** `~/Library/Application Support/Claude/claude_desktop_config.json`  
   - **Windows:** `%APPDATA%\Claude\claude_desktop_config.json`  

   Example configuration:  
   ```json
   {
     "mcpServers": {
       "document-vault": {
         "command": "npx",
         "args": [
           "-y",
           "@modelcontextprotocol/server-filesystem",
           "/Users/username/Documents/Property-Docs"
         ]
       }
     }
   }
	3.	Restart Claude Desktop — now you can ask it to read, organise, and manage your chosen folder.

## Support
- If you need any help setting up or using Document-Vault, just email us at **hello@biznezstack.com** and our team will be happy to assist you.  
- Your calendar data never leaves your machine — it’s private and secure.  


## Example Use Cases
	•	Estate Agent: “List all files in my New Listings folder and show me the largest photos.”
	•	Landlord: “Find the tenancy agreement for 22 High Street and tell me the expiry date.”
	•	Small Business Owner: “Search my invoices folder for ‘ACME Ltd’.”

## Security
	•	Claude can only see the folders you allow.
	•	Your documents never leave your computer.
	•	You remain in full control of what’s accessible.

## License & Attribution

Originally developed as the Filesystem MCP Server in the Model Context Protocol reference servers.
Adapted for the Biznezstack marketplace to help estate agents, solo entrepreneurs, and small businesses manage documents easily.
Licensed under the MIT License — see LICENSE for details



## License

This MCP server is licensed under the MIT License. This means you are free to use, modify, and distribute the software, subject to the terms and conditions of the MIT License. For more details, please see the LICENSE file in the project repository.
