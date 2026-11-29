# Public service, private deployment access

I built this portfolio as a Next.js site with a separate Socket.IO demo service. The website runs on Vercel. The demo service runs in Docker on Oracle Cloud behind Nginx. This case study follows the change that moved server management and automated deployment to private access while keeping the public application available.

## Architecture

```mermaid
flowchart LR
    Visitor["Visitor"] -->|"HTTPS"| Frontend["Next.js on Vercel"]
    Visitor -->|"Secure WebSocket"| Public["Nginx on Oracle Cloud"]
    Public --> Backend["Socket.IO on the internal Docker network"]
    Operator["Operator"] --> Private["Tailscale"]
    CI["GitHub Actions"] --> Private
    Private -->|"SSH"| Host["Oracle Cloud host"]
```

The browser loads the interface from Vercel and connects to the demo endpoint over a secure WebSocket. Nginx terminates TLS and forwards traffic to the container. I moved both operator SSH and GitHub Actions deployment access to Tailscale before closing public SSH. This kept the management change separate from the application’s public traffic.

## Verification

| Check | Observed result |
| --- | --- |
| Private administration | A fresh SSH session over Tailscale worked. |
| Public management access | An SSH attempt from outside the private network timed out. |
| Automated deployment | The GitHub Actions deployment completed through the private route. |
| Public application | The health endpoint returned HTTP 200 and the browser demo responded to `/help`. |

The health check confirms that the service is up. The browser check also exercises the secure WebSocket path through Nginx and the application’s message handling.

[Open the live demo](https://www.aftekeli.me/chat/demo) · [View the portfolio](https://www.aftekeli.me/en) · [Back to the GitHub profile](https://github.com/aftekeli)
