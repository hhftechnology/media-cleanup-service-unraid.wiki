# Media Cleanup Service for Unraid: A Complete Guide

Are you tired of managing storage space for your daily TV shows? Do you find yourself regularly having to clean up old episodes manually? The Media Cleanup Service container is here to help! This guide will walk you through setting up and using the service on your Unraid server, with various configuration scenarios to match your needs.

## ⚠️ IMPORTANT SAFETY WARNINGS

Before proceeding with the installation and use of this service, please read and understand these critical warnings:

1. **Data Loss Risk**: This service is designed to permanently delete media files. Once files are deleted, they CANNOT be recovered unless you have backups. The deletion is immediate and bypasses the recycle bin.

2. **No Built-in Recovery**: The service does not include any file recovery capabilities. Deleted files are permanently removed from your system.

3. **Verification Required**: Always run the service in dry-run mode first (`dry_run: true` in config) to verify what would be deleted before enabling actual deletions.

4. **Backup Critical**: Maintain regular backups of your important media files. This service should not be your only method of media management.

5. **Permission Issues**: Incorrect permissions can lead to unintended file access or failed deletions. Always verify PUID/PGID settings.

6. **Network Dependencies**: Service relies on network access to Plex/Sonarr. Network issues could cause synchronization problems.

7. **API Token Security**: Your Plex and Sonarr API tokens provide full access to these services. Keep them secure and never share configurations containing these tokens.

### Required Safety Precautions

Before running this service:

1. **Create Backups**: Set up a backup system for critical media files.
2. **Test in Isolation**: First test the service with a small, non-critical media collection.
3. **Verify Settings**: Double-check all paths and configuration settings.
4. **Monitor Logs**: Regularly check logs for unexpected behavior.
5. **Set Notifications**: Configure Unraid notifications to alert you of any issues.

### Recommended Safety Settings

```yaml
cleanup:
  dry_run: true  # Start with dry run enabled
  safety_threshold: 1000  # Maximum files to process in one run
  backup_enabled: true   # Enable backup checks
  notification_enabled: true  # Enable notifications
```

## Table of Contents
- [Quick Start](#quick-start)
- [Understanding the Service](#understanding-the-service)
- [Installation Methods](#installation-methods)
- [Configuration Scenarios](#configuration-scenarios)
- [Advanced Usage](#advanced-usage)
- [Troubleshooting](#troubleshooting)
- [Best Practices](#best-practices)

## Quick Start

The fastest way to get started is through the Unraid Community Applications. However, if you prefer manual installation, you can use the Docker Hub image directly:

```bash
docker run -d \
  --name=media-cleanup \
  -v /path/to/config:/config \
  -v /path/to/media:/data:ro \
  -e PUID=99 \
  -e PGID=100 \
  -e TZ=America/New_York \
  hhftechnology/media-cleanup-service-unraid:latest
```

## Understanding the Service

The Media Cleanup Service is designed to automatically manage your media library by:
- Removing old episodes from daily shows based on age
- Keeping your Plex and Sonarr databases in sync
- Managing storage space efficiently
- Providing detailed logs of all operations

The service can work with either Plex, Sonarr, or both, giving you flexibility in how you manage your media.

## Installation Methods

### Method 1: Community Applications (Recommended)
1. Open the Unraid web interface
2. Navigate to the "Apps" tab
3. Search for "Media Cleanup"
4. Click "Install"

### Method 2: Docker Hub Template
1. Click "Add Container" in the Docker tab
2. Paste this template:

```xml
<?xml version="1.0"?>
<Container version="2">
  <Name>media-cleanup</Name>
  <Repository>hhftechnology/media-cleanup-service-unraid</Repository>
  <Registry>https://hub.docker.com/r/hhftechnology/media-cleanup-service-unraid/</Registry>
  <Network>bridge</Network>
  <Privileged>false</Privileged>
  <Support>https://forums.unraid.net/topic/XXXXX-support-media-cleanup-service/</Support>
  <Overview>Automated media cleanup service for Plex and Sonarr</Overview>
  <WebUI/>
  <TemplateURL/>
  <Icon>https://raw.githubusercontent.com/your-repo/media-cleanup/master/icon.png</Icon>
  <ExtraParams/>
  <PostArgs/>
  <CPUset/>
  <DateInstalled></DateInstalled>
  <DonateText/>
  <DonateLink/>
  <Config Name="Config Path" Target="/config" Default="/mnt/user/appdata/media-cleanup" Mode="rw" Description="Configuration files path" Type="Path" Display="always" Required="true" Mask="false"/>
  <Config Name="Media Path" Target="/data" Default="/mnt/user/media" Mode="ro" Description="Media files path" Type="Path" Display="always" Required="true" Mask="false"/>
  <Config Name="PUID" Target="PUID" Default="99" Mode="" Description="User ID" Type="Variable" Display="advanced" Required="true" Mask="false"/>
  <Config Name="PGID" Target="PGID" Default="100" Mode="" Description="Group ID" Type="Variable" Display="advanced" Required="true" Mask="false"/>
  <Config Name="Timezone" Target="TZ" Default="America/New_York" Mode="" Description="Timezone" Type="Variable" Display="advanced" Required="true" Mask="false"/>
</Container>
```

### Method 3: Docker Run Command
For those who prefer command-line control:
```bash
docker run -d \
  --name=media-cleanup \
  -v /mnt/user/appdata/media-cleanup:/config \
  -v /mnt/user/media:/data:ro \
  -e PUID=99 \
  -e PGID=100 \
  -e TZ=America/New_York \
  --restart unless-stopped \
  hhftechnology/media-cleanup-service-unraid:latest
```

## Configuration Scenarios

### Scenario 1: Daily News Show Cleanup
Perfect for keeping your news show library tidy by removing episodes older than 2 days.

```yaml
# config.yaml
cleanup:
  days_threshold: 2
  media_root: /data/tv/news
  delete_empty_dirs: true

sonarr:
  enabled: true
  host: http://sonarr:8989
  api_key: your_api_key_here

plex:
  enabled: true
  url: http://plex:32400
  token: your_token_here
```

### Scenario 2: Sports Highlights Management
Keep only the last week of sports highlights while maintaining a clean library structure.

```yaml
cleanup:
  days_threshold: 7
  media_root: /data/tv/sports
  delete_empty_dirs: true
  dry_run: false

sonarr:
  enabled: true
  host: http://sonarr:8989
  api_key: your_api_key_here
```

### Scenario 3: Talk Show Archive
Maintain a rolling 30-day archive of talk shows while optimizing storage.

```yaml
cleanup:
  days_threshold: 30
  media_root: /data/tv/talk_shows
  delete_empty_dirs: true

plex:
  enabled: true
  url: http://plex:32400
  token: your_token_here
```

## Advanced Usage

### Scheduled Cleanup
You can schedule the cleanup process using Unraid's built-in cron functionality:

1. Install User Scripts plugin
2. Create a new script:
```bash
#!/bin/bash
docker exec media-cleanup python /app/cleanup.py
```
3. Schedule it to run daily at midnight

### Multiple Configurations
You can run multiple instances of the container for different media types:

```bash
# Instance for news shows
docker run -d \
  --name=media-cleanup-news \
  -v /mnt/user/appdata/media-cleanup/news:/config \
  -v /mnt/user/media:/data:ro \
  hhftechnology/media-cleanup-service-unraid:latest

# Instance for sports
docker run -d \
  --name=media-cleanup-sports \
  -v /mnt/user/appdata/media-cleanup/sports:/config \
  -v /mnt/user/media:/data:ro \
  hhftechnology/media-cleanup-service-unraid:latest
```

## Troubleshooting

### Common Issues and Solutions

1. Container won't start
   - Check PUID/PGID settings
   - Verify path permissions
   - Check config file syntax

2. Files not being deleted
   - Confirm paths in config.yaml
   - Check API keys/tokens
   - Review logs for errors

3. Plex library not updating
   - Verify Plex token
   - Check Plex server URL
   - Ensure Plex is accessible from container

### Accessing Logs
```bash
# View container logs
docker logs media-cleanup

# Access detailed logs inside container
docker exec -it media-cleanup cat /config/logs/media_cleanup.log
```

## Critical Safety Measures

### Data Protection Strategy

The service has significant power to delete files. Follow these essential safety measures:

1. **Backup System Impleme

1. Always start with a dry run
   ```yaml
   cleanup:
     dry_run: true
   ```

2. Use read-only mounts for media directories
   ```bash
   -v /mnt/user/media:/data:ro
   ```

3. Regular backup of configuration
   ```bash
   cp -r /mnt/user/appdata/media-cleanup /mnt/user/backups/
   ```

4. Monitor disk space usage
   ```bash
   docker exec media-cleanup df -h /data
   ```

## Getting Help

If you encounter any issues or need assistance:
1. Check the [GitHub repository](https://github.com/hhftechnology/media-cleanup-service)
2. Visit the [Unraid Community Forums](https://forums.unraid.net)
3. Review the container logs for detailed error messages

Remember to always backup your data before making significant changes to your media management setup.

---

This guide is maintained by the HHF Technology team. For updates and more information, visit our [GitHub repository](https://github.com/hhftechnology/media-cleanup-service).
