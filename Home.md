Welcome to the threat-analysis-brokerage (TAB) wiki!

# Vision 
To make top tier security services available to niche use cases via a pay per use brokerage model 
*** 
To bring a choice of the securities industries best threat protection services to niche platforms and markets via a common console. 
***
To provide open sourced plugins for niche platforms giving them access to a choice of pay per use industry threat protection services via a common brokerage console. 
# Value Proposition

A target user gains value in the following way:
* In the context of a niche area (Web Site Builder, Browser Plugin, Forum Tool...) the user either feels the need for some level of value add security service or sees availability.
* They go to plugins browser page for their niche area
* They the download the plugin install it in the way typical for there niche platform.
* An account is created for them in the service console.
* The plugin uses security services applicable to the niche problem space to provide some security value add. 
* Typically the plugin will default to the cheapest vendor / service in each applicable category.
* User can view the activity of the plugin in the console account 
* User can make a-la-carte choices across providers for each of the services required by the plugin. 


# Rationale

## Security As A Service
Cyber Security outfits increasingly exposing their offerings as cloud services. These cloud services typically provide the back bone of the vendors main product offerings, show case they tech to the security community and ( with metering or quotas layer added ) also provide ways for security vendors to sell into OEM and niche markets more easily. 

## The Long Tail of Niche Platforms
Mean while the technology world is increasingly diverse with more and more niche systems, platforms and communities gain momentum. The industry continues its march from a few platforms for many to many platforms for a few. Each of those platforms is a potential for some kind of security offering if not least for peace of mind. There is a growing long tail such niche platforms. Mainstream vendors cannot keep up with this diversity and don't tailor services to them.

## The Rise of The Plugin Eco Systems
These niche areas typically have their own nuanced plugin architecture and an eco system of plugins that provide value add of some description. When they plugin connects to a wider service they are often called 'integrations'. More often than not some kind of security related value can be added to the platform by using the platforms plugin architecture. 

## The Problem
These niche markets are often to small and fluid for mainstream security providers to invest time developing an integration to expose there services in directly.

A single security provide may not cover all the services and capabilities needed by a plugin for a particular niche market, in many cases a combination of services from across vendors may be the best fit.

The community or platform provider for the niche area could make a plugin available for a specific vendor. But typically they don't for a variety of reason, perhaps (a) They don't want to be tied to a single vendor. (b) The effort for a specific vendor does not seem worth it or appropriate. So they either do not provide one at all or only provide only a low brow de facto solution. The result is as you go don the long tail there is either no security or a single low brow best effort.

In summary, as you go down the long tail it makes less for either security service vendors or community / niche platform providers to create single security service integrations so they don't. Vendors focus further up the tall neck where the pickings are rich and niche eco system offer a poor de-facto if anything. 

## The Opportunity
So there is opportunity to for a middle man to offer an a-la-carte menu of threat analysis services to this long tail of niche markets via custom built plugins in a way that the neither the vendors nor the niche markets could do them selves. This makes sense because the value add of choice and flexibility across vendors at the lower cost of developing a single plugin makes it worth while. In addition a core principle would to open source the plugin so the community is empowered to enhance it. 

So the model consists of three component: 

1. A common console where users pick and choose the services from providers they want (cost vs efficacy) for each plugin, manage any plugin configuration and view value add reports. 

2. A behind the scenes brokerage API that handles services requests from the customers plugin(s) and routes them to the configured services with metering etc. This component is invisible to the user.

3. An easy to use plugin users deploy into there niche environment that uses the security services they have chosen to enable. The plugin conforms to the plugin architecture of the environment and provides security value add via the brokerage API.

The first part, the console and API broker to the actual services is common to all niche areas where as a plugin would be developed for each niche area. A user with multiple plugins would manage both in the same console.

## How do Security Vendors Benefit?
The get exposure of their services to new niche markets via easy to use integrations they would otherwise not be able to reach.  

## How do Users in Niche Communities Benefit?
They get access to industry's best threat analysis services packaged ready for their niche area.
They are are able to quickly pick and choose and change between providers and services.  
Common pay as you use billing between services
Common dashboard across services and integrations

# Example Niche Integrations 

Examples of niche platforms that would be candidates for an integration. 

* Forums such as Slack, Teams, Basecamp
* Web Site Builders & Frameworks: WordPress, Django, Joomla,  Wix
* Browser Plugins: Chrome, FireFox
* Desktop: AMSI, Chromebook App, Window Context Menu
* Server: ISS Server, Apache Server, Mail Milter, 

# Typical User Stories

## Joe Platform Developer 
Joe is the technology lead in a startup creating a new platform that b2b customers deploy to allow there customers shares user content.  It needs some malware scanning capability users of his platform can install. He does not have time to look at all the options so creates an integration with TAB for now where his uses can choose what services they use. 

## Sally Tech Savvy Small Business Owner
Sally runs an underwater basket weaving company. She runs a Slack forum for user to discuss her products and uses Basecamp for her internal team project manager and uses WordPress for her web site. Sally is smart and has TAB integration plugins installed for Basecamp, Word Press and Slack all using the same account. She can choose what service she uses for each and see activity in the central TAP console. She's also got here 5 employees to install the Chrome plugin on there PC's to scan documents. 

# Monetisation 

* Metered billing pay as you go model 
* Itemised to individual service usage 
* Offer a selection of services for each integration (price vs. privacy, efficacy and reporting)
* Fail open - Degrade back to free tier or minimum when credits used up
* Some level of communal hourly free tier for light usage 

