# Vulnerability Assessment Report

## Findings Summary

| ID   | Title                      | Host:Port        | Risk   | Evidence                                |
|------|----------------------------|------------------:|--------|-----------------------------------------|
| F-001| Directory listing enabled  | 172.25.0.10:3000  | Medium | evidence/juice_uploads_listing.png      |

## Detailed Findings

### F-001 — Directory listing enabled
*Host:* 172.25.0.10:3000  
*Risk:* Medium  
*Evidence:* ~/assessment/evidence/juice_uploads_listing.png  

*Description:*  
The /uploads/ path returns a directory listing exposing files.

*Impact:*  
Sensitive files could be exposed to unauthorized access.

*Recommendation:*  
Disable directory listings in the web server configuration (e.g., Apache Options -Indexes or Nginx autoindex off), remove sensitive files, and add an index page.

