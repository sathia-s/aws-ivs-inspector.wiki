This guide walks you through the AWS IVS Inspector, a web application built to simplify the management of your Amazon IVS live streams.
Authentication:
When you first access the AWS IVS Inspector, you'll be greeted with a login screen where you'll need to enter the pre-generated credentials by the backend to access the dashboard.


### Main Layout:

This layout provides a consistent look and feel across different pages of the application. It includes a header with the application's logo, the current page's name, and some important controls. These controls let you switch between different AWS accounts and regions, which is useful if you manage streams in multiple locations.

On the left side, a sidebar pops out when you need it. This sidebar acts like a navigation menu, allowing you to jump between different sections of the application, such as the dashboard, channel list, and live channel view. It also displays your username and a logout button.

The main content area takes up the rest of the screen. This is where the specific content for each page, like the channel details or live stream metrics, is displayed. The layout file ensures that this content is always positioned correctly, regardless of size.

Essentially, the MainLayout.vue file acts as the foundation of the application, providing a consistent structure and navigation while allowing for dynamic content to be loaded and displayed based on the user's actions.


### Dashboard:



The dashboard is the application's default page and part of MainLayout. It displays key statistics about your IVS usage over the past 24 hours. For example, you can see the total number of minutes streamed, the peak concurrent streams, and the total data transferred. This gives you a quick snapshot of your streaming activity and helps you understand how your usage is trending.

The dashboard also shows your current quotas for different IVS resources, such as the number of channels you can create and the maximum concurrent streams you can have. This information is crucial for planning your streaming infrastructure and ensuring you don't exceed your limits.

For instance, the quota information is displayed in a table format, clearly showing the quota name, the provisioned value, and how much of the quota you've already used. It gives you insights into making informed decisions about your streaming infrastructure and resource allocation.


### Channel List:

The page is divided into two panels: the channel list (if the channel exists) on the left and the channel details summary on the right, displayed on demand.

The list of your channels, each displaying essential details like the channel ID, name, latency mode, and authorization status. This allows for a quick scan to identify specific channels and their configurations. A handy search bar lets you quickly filter the list by channel ID or name, making it easy to find the desired channel(s).

Clicking on a channel in the list reveals more detailed information in the adjacent panel, which consists of two key sections. The first section displays the channel's core configuration details, like its current state (live, offline), health status, and the number of concurrent viewers. This gives you an immediate understanding of the channel's operational status.

The second section lists each session, including its unique ID, start and end times, and whether any errors occurred during the stream. This historical view helps you track channel usage and identify potential issues.

To make navigation easier, click on a session in the table to view its detailed information. This takes you to a dedicated page where you can analyze the session's performance metrics, view event logs, and troubleshoot any problems that might have occurred.

Furthermore, the component allows you to load more sessions as needed, ensuring you can access a comprehensive history even for channels with frequent streaming activity. A search bar lets you quickly filter the session list by ID, making it easy to find specific sessions.

The page also intelligently handles large lists of channels. Suppose you have more channels than can be displayed at once. A "Load more" button lets you fetch and display additional channels as needed. This ensures a smooth experience even when managing a large number of channels.


### Live Channels:

It provides a clear and concise view of your live channels, allowing you to quickly assess their status and performance. Each session in the list displays essential information about the live stream, such as the channel ID, stream ID, start time, and the current state of the stream (like "Live" or "Disconnected"). This gives you an immediate snapshot of which channels are actively streaming and how they are performing.

Like the main channel list, you can search for specific live streams using the channel ID. This is particularly useful if you manage many channels and need to locate a particular live stream quickly.

Clicking on a live stream in the list on demand reveals more detailed information about the channel running that stream. This includes the channel's configuration settings, such as ARN, latency mode, and authorization status.

The page is webhook to list the channels when they are live, which means the new session automatically gets added to the list instead of you manually refreshing the page to list the current live channels. This ensures a smooth experience even when monitoring a large number of concurrent live streams.


### Session Details:

When the session details page loads, it fetches data about a specific session, including its current state (like "Live" or "Inactive"), the number of viewers, and technical details about the video and audio settings. It also pulls in historical data to display charts of key metrics like bitrate, framerate, and viewer count over time, which are stored in the DynamoDB table. This helps you understand the overall health and quality of your stream.

For example, you can see if your bitrate dropped significantly at any point, which might indicate a problem with your internet connection or encoder settings. You can also see how many viewers were watching at different times, which can be useful for understanding your audience's engagement.

Beyond the charts, the page also lists important events that occurred during the stream, such as when it started, when it ended, and any errors that might have occurred. For certain events, like "Stream starvation" (which happens when your internet connection isn't fast enough to send the video data), you can click to get more information and troubleshooting tips.