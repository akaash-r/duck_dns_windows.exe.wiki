This page explains how to use the DuckDNS Updater executable effectively.

## Getting Started

When you run duckdns_updater.exe, the GUI will display input fields for:

- **DuckDNS Subdomain:** Enter your DuckDNS subdomain.
- **DuckDNS Token:** Enter your API token (the input is masked for security).
- **Update Interval (minutes):** Specify how often (in minutes) the updater should run.

## Operating the Application

1. **Enter Details:**  
   Provide your DuckDNS subdomain, token, and desired update interval.

2. **Start Updater:**  
   Click the **Start** button to begin periodic updates. The application will:
   - Validate your inputs.
   - Launch a background thread that sends an update request to DuckDNS at the specified interval.
   - Log each update response in the log area.

3. **Stopping the Updater:**  
   - Click the **Stop** button to signal the background thread to stop.
   - The log area will display a message indicating that the updater has been stopped.

## Logging and Monitoring

- **Log Area:**  
  All actions, responses from DuckDNS, and error messages are timestamped and displayed.
- **Real-Time Feedback:**  
  The GUI updates automatically so you can monitor the status of your update requests.
