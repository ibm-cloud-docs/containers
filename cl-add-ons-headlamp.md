---

copyright:
  years: 2024, 2026

lastupdated: "2026-12-09"


keywords: change log, version history, Headlamp

subcollection: containers

---

{{site.data.keyword.attribute-definition-list}}




# Headlamp add-on version change log
{: #cl-add-ons-headlamp}


Patch updates
:   Patch updates are delivered automatically by IBM and don't contain any feature updates or changes in the supported add-on and cluster versions.

Release updates
:   Release updates contain new features or changes in the supported add-on or cluster versions. You must manually apply release updates to your add-on.

To view a list of add-ons and the supported cluster versions, run the following command or see the [Supported cluster add-ons table](/docs/containers?topic=containers-supported-cluster-addon-versions).

```sh
ibmcloud ks cluster addon versions
```
{: pre}


## Supported versions
{: #cl-add-ons-headlamp-supported-versions}

| Add-on version | Supported Kubernetes versions |
|---|---|
| `0.1.0` | `>=1.31.0 <1.38.0` |
{: caption="Supported Headlamp add-on versions" caption-side="bottom"}


Review the version history for Headlamp.
{: shortdesc}


## Version 0.1.0
{: #cl-add-ons-headlamp-0.1.0}


### 09 December 2026, Version 0.1.0 - headlamp-0.1.0-386758544
{: #cl-add-ons-headlamp-headlamp-010-386758544}

[Default version]{: tag-green}

- Removed 'nginx.ingress.kubernetes.io/configuration-snippet' ingress annotation to enable Nginx to Traefik migration 
- `nginx 0.1.0-386758544`


### 03 November 2026, Version 0.1.0 - headlamp-0.1.0-380724406
{: #cl-add-ons-headlamp-headlamp-010-380724406}

[Default version]{: tag-green}

- `headlamp v0.46.0`
- `nginx 0.1.0-380724406`


### 03 November 2026, Version 0.1.0 - headlamp-0.1.0-381793236
{: #cl-add-ons-headlamp-headlamp-010-381793236}

[Default version]{: tag-green}

- `nginx 0.1.0-381793236`


### 16 October 2026, Version 0.1.0 - headlamp-0.1.0-377245860
{: #cl-add-ons-headlamp-headlamp-010-377245860}

[Default version]{: tag-green}

- Headlamp deployment restarts when a dependency configmap/secret changes 
- `nginx 0.1.0-377245860`


### 29 September 2026, Version 0.1.0 - headlamp-0.1.0-371553758
{: #cl-add-ons-headlamp-headlamp-010-371553758}

[Default version]{: tag-green}

- `nginx 0.1.0-371553758`


### 22 September 2026, Version 0.1.0 - headlamp-0.1.0-370836550
{: #cl-add-ons-headlamp-headlamp-010-370836550}

[Default version]{: tag-green}

- `nginx 0.1.0-370836550`


### 24 August 2026, Version 0.1.0
{: #cl-add-ons-headlamp-}

[Default version]{: tag-green}

- `headlamp v0.44.0`
- `nginx 0.1.0-360106067`


### 30 July 2026, Version 0.1.0 - headlamp-0.1.0-358109573
{: #cl-add-ons-headlamp-headlamp-010-358109573}

[Default version]{: tag-green}

- Security context options applied on pod level 
- `nginx 0.1.0-358109573`


### 23 July 2026, Version 0.1.0 - headlamp-0.1.0-356396053
{: #cl-add-ons-headlamp-headlamp-010-356396053}

[Default version]{: tag-green}

- Added support for Traefik
- `nginx 0.1.0-356396053`


### 14 July 2026, Version 0.1.0 - headlamp-0.1.0-353565104
{: #cl-add-ons-headlamp-headlamp-010-353565104}

[Default version]{: tag-green}

- `nginx 0.1.0-353565104`


### 25 June 2026, Version 0.1.0 - headlamp-0.1.0-348715568
{: #cl-add-ons-headlamp-headlamp-010-348715568}

[Default version]{: tag-green}

- `headlamp v0.43.0`


### 20 May 2026, Version 0.1.0 - headlamp-0.1.0-341854816
{: #cl-add-ons-headlamp-headlamp-010-341854816}

[Default version]{: tag-green}

- {'Hybrid public-private OIDC': 'OIDC backchannel routed over private network'}
- securityContext is defined for containers
- `headlamp v0.42.0`


## Version 0.0.1
{: #cl-add-ons-headlamp-0.0.1}


### 07 April 2026, Version 0.0.1
{: #cl-add-ons-headlamp-001}

- initial release
