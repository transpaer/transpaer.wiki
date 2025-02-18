# Goals

Create an app / web-service using which people can improve their consumption habits:
 - find more sustainable, more ethical alternatives (e.g. buy chocolate brand that obtains their cocoa from sustainable sources)
 - learn about social responsibility of companies (e.g. avoid fast fashion companies)
 - enable people who are not interested in sustainability to find simple and cost-effective ways to improve their footprint (e.g. suggest taking broken clothes to a local repair shop to save money on clothing) 
 - learn more eco-friendly lifestyle (e.g. suggest plant-based alternatives to meat)
 - promote more sustainable local businesses to help them grow (e.g. buying phone from a company that offers refurbishing of their old phones)

Sustainability, eco-friendliness, social responsibility and all that staff does not have to be the only goal of the project. If anybody has a good reason to prefer or avoid some type of products then it can be included (e.g. avoiding products that fuel income of regimes waging or threatening with wars) and any of such reasons would be an opt-in for users. 

# Similar projects

There are many companies offering advisory to other companies about sustainability of their supply chains. The way we stand out is that we are focusing on the end consumers. Thus we plan to make all our data and algorithms open and free to access.

# Current features

We have prepared a demo showcasing some of the features we want to implement: https://sustainity.dev/

At the current stage we are trying to gather as much information available publicly as possible. There are many organizations that certify producers or products satisfying some chosen by them criteria. Some of them offer their data in a computer-readable format. We can take them, and try to combine them (figuring out if they refer to the same items or companies) to give the users a summary and some evaluation if the products are good or are there better alternatives.

Currently we offer a simple text search where users can search for a product or company with a text phrase, EAN, GTIN or website address. E.g. if a user enters "fairphone" they will see a list of results including one company and several phone models. After selecting them, they can read a short description (coming from Wikidata), learn that Fairphone is a "B Corporation" and some of their phones were certified by TCO. Using that info we score each product in some categories. Each product page also shows the top-scoring products from the same categories as alternatives.

Users can see all the information that was used for that scoring, e.g. information about certifying organizations, to continue the research on their own.

That demo is far from being complete as the data is patchy. Only the category of electronic devices gives has enough information to give a decent experience but this will improve as we add more data sources.   

# Future features

Aside of that we want to:
 - implement barcode scanning to simplify looking for items (e.g. while shopping in a physical shop)
 - implement a map search (both to actively search with phrases to find local producers, events, jobs, vegan restaurants, eco-friendly shops, but this feature will also help people discover sustainable options simply by browsing and looking around)

Currently the demo is available as a web-page, but we also want to implement
 - a mobile application for ease on use on a mobile phone
 - implement browser extensions integrating with shops augmenting them with our data or warning about non-sustainable content

All those features require interpreting and processing a lot of data, so we are in progress of preparing a file format standard that will facilitate sharing the information between the producers, certifying organizations and us. 

Those are just some basic feature ideas, and we expect to learn more more detailed ideas as the project grows. We should connect with experts and researchers to develop them, because they will know all the nuances that we don't realize (e.g. palm oil production is a major cause of deforestation, but turns out that the palm oil tree is the most effective plant to produce oil from, so the solution is not to buy products made with oil from other plants, because those may have even worse impacts, but to buy products made with oil produced with sustainable methods minimizing deforestation and other impacts).

The end-goal of the project is to aid creation of a fully circular economy where products are designed to be easily recycled or bio-degraded and the cost of recycling is included in their price. Ultimately, the data we need would cover all details of the supply chain of companies, so we can exactly trace the sources of all components or ingredients of a given product. That data does not exist right now, but if enough people change their consumption habits, this will be a market force strong enough to shift the corporate mindset and open a way to a real free-market circular economy.

# Funding

To stay credible we need to avoid any form of corporate sponsoring or investments so the only source of initial income is:
 - crowd funding
 - private donations
 - government grants

Once the project becomes more popular, alternative sources of income may include:
 - partnering with shops to get paid for purchases generated by traffic from our website
 - advertisements or highlights in search results, but only for companies aligned with our Goals (after all, we effectively already are an advertising platform for such companies)
 - help companies to make the data about their products open (effectively they pay us to prepare the data about them in the aforementioned format that we can easily incorporate in our data processing pipeline)
 - features not related to sustainability (Most of the features we are going to implement are meant to benefit the society, so in principle we should offer them to our users cost-free. But it's easy to implement other user preferences not related to sustainability (e.g. does the product come from customers country?) Those features could be paid.)

# Current challenges

The project currently has one member who can devote only a few hours per week. The project needs more hands to work on it, and that means money to pay for that work. The current priority is to start fundraising so the people involved can leave their jobs and start working on this project (part time at the beginning, but in the end full time). Most help is needed thus with fundraising, community management, grant applications, etc. 