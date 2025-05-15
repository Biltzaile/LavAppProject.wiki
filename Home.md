## **Troubleshooting**

### **Common Issues**

1. **Python or Node.js not installed**
    - Error: The script will exit with a message indicating the missing prerequisite.
    - Solution: Install Python or Node.js as needed.
2. **Port conflicts**
    - Error: Messages about ports 8001 or 5173 already being in use.
    - Solution: Stop any processes using these ports or modify the port configurations.
3. **Dependencies installation failures**
    - Error: pip or npm errors during dependency installation.
    - Solution: Try running the installation commands manually to see detailed error messages.
4. **API connection issues**
    - Error: Frontend unable to connect to the backend API.
    - Solution: Verify that both servers are running and check the **`.env`** file for the correct API URL.

### **Line Ending Issues**

The repository uses specific line ending configurations for different file types. If you encounter issues with scripts not running properly, check the line endings:

- Windows scripts (**`.cmd`**, **`.bat`**) use CRLF line endings
- Unix scripts, Python, and JavaScript files use LF line endings

Git is configured to handle this automatically through the **`.gitattributes`** file.