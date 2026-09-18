
# Enabling Virtual Host-Style Bucket Access

VersityGW supports two primary styles for addressing buckets in S3 requests: path-style and virtual host-style. This page explains how to enable and use virtual host-style access, its implications, and how it differs from the default path-style access. When virtual host-style access is enabled, the service still accepts path-style requests as well.

***

## What Is Virtual Host-Style Access?

In virtual host-style access, the bucket name is included as part of the domain in the request URL. This method is often required for certain use cases such as CNAME-style custom domains, SSL certificate management, or when interacting with tools that assume AWS-style virtual host URLs. This can also be useful as a form of load balancing to assign a subset of buckets to individual servers.

**Format:**
```
https://<bucket>.<VGW_VIRTUAL_DOMAIN>/
```
**Example:**
```
https://mybucket.example.com/
```
In this example:

* mybucket is the name of the bucket
* example.com is the configured virtual domain

⚠️ Important: All subdomains of your virtual domain (e.g., `*.example.com`) must be reserved exclusively for buckets. This generally means configuring DNS entries or using a wildcard DNS record that maps all subdomains of the virtual domain to the IP address of the gateway.

***

## Configuring Virtual Host-Style Access

**Set the Virtual Domain:**

Configure your service with the desired virtual domain. This can be set via an environment variable or configuration option:
```
   --virtual-domain value, --vd value      enables the virtual host style bucket addressing with the specified arg as the base domain [$VGW_VIRTUAL_DOMAIN]
```
for example:
```
--virtual-domain example.com
```
**DNS Setup:**

Ensure your DNS provider routes all subdomains of the virtual domain to your service. You can:
* Add individual A/AAAA/CNAME records for each bucket subdomain (e.g., mybucket.example.com), or
* Use a wildcard DNS entry (e.g., *.example.com) pointing to your service.

**SSL Certificates (Optional but Recommended):**

If you're serving over HTTPS, ensure your SSL certificate covers all subdomains. A wildcard certificate (e.g., `*.example.com`) may be necessary.

***

## How Is This Different from Path-Style Access?

**Path-Style Access (Default):**
```
https://<VGW_ENDPOINT>/<bucket>
```

**Example:**
```
https://s3.example.com/mybucket
```
In path-style access:

* The bucket name is included in the URI path.
* No DNS configuration is required.
* Compatible with most clients and SDKs without additional setup.

Virtual host-style S3 API access is separate from the dedicated
[Static Website Hosting](./Static-Website-Hosting) endpoint. The S3 endpoint
accepts authenticated API operations, while the website endpoint provides
anonymous `GET`, `HEAD`, and `OPTIONS` access with index documents, custom
errors, and redirects.

***

## References

[AWS Documentation: Virtual Hosted-Style Access](https://docs.aws.amazon.com/AmazonS3/latest/userguide/VirtualHosting.html#virtual-hosted-style-access)