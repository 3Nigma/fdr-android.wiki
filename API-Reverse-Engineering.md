# API access point

http://media.freedomainradio.com/api/

Call procedure:

?method=_[method name]_&_[other arguments]_

# Methods

A call with a wrong _[method name]_ will output the following response (Http Code 200) :
```
{
    id: null,
    error: {
        errorName: "InvalidRequest",
        errorMessage: "You must supply an API method name."
    }
}
```

## ListPopularTags

### Arguments
* _none_

A correct call will return the following message (Http Code 200) :
```
{
    id: null,
    result: {
        podcastTags: [
            {
                _id: {
                    $id: "530ae72f75b6961025000a17"
                },
                tagName: "statism",
                tagID: "530ae72f75b6961025000a17",
                podcastCount: 579
            },
            ...
        ]
    }
}
```

### Examples
* http://media.freedomainradio.com/api/?method=ListPopularTags

## QueryPodcasts

### Arguments

* tags: 
    * the desired tag name that could be obtain by calling the ```ListPopularTags``` method

A correct call would produce the following result (Http Code 200) :
```
{
    id: null,
    result: {
        podcasts: [
            {
                num: 2992,
                isActive: true,
                title: "The Myth of Small Government ",
                link: "http://cdn.freedomainradio.com/FDR_2992_Myth_of_Small_Government.mp3",
                youTubeURL: "",
                date: 1433597640,
                length: 1466,
                fileSize: 17597619,
                description: "If there was a government which provided a standing military (only for defense) and a basic court of law - would you support such a government? Stefan Molyneux examines the myth of small government.",
                isPublished: true,
                timestamps: "",
                podcastID: "5572f72e8ead0efd0d8b81d1",
                urls: [
                    {
                        urlType: "youtube",
                        value: ""
                    },
                    {
                        urlType: "audio",
                        value: "http://cdn.freedomainradio.com/FDR_2992_Myth_of_Small_Government.mp3"
                    },
                    {
                        urlType: "vimeo",
                        value: null
                    },
                    {
                        urlType: "dailymotion",
                        value: null
                    }
                ],
                author: {
                    name: "Stefan Molyneux",
                    email: "host@freedomainradio.com",
                    website: "http://www.freedomainradio.com/"
                },
                tags: [
                    {
                        tagName: "anarchism",
                        tagID: "530ae72f75b6961025000a13"
                    },
                    {
                        tagName: "anarchy",
                        tagID: "531e94e475b6969823000074"
                    },
                    {
                        tagName: "government",
                        tagID: "542f9ded0868ce4b348b6800"
                    },
                    {
                        tagName: "military",
                        tagID: "530ae72f75b6961025000ae9"
                    },
                    {
                        tagName: "minarchism",
                        tagID: "530ae72f75b6961025000ae7"
                    }
                ],
                transcripts: [
                    
                ],
                tagCount: 5,
                transcriptCount: 0
            },
            ...
        ]
    }
}
```
which is similar but not identical to the ```ListPodcastFeedItems``` call.

A call with a wrong/unregistered tag would yield (Http Code 200):
```
{
    id: null,
    error: {
        errorName: "InvalidTags",
        errorMessage: "The following tags could not be found: #####"
    }
}
```

### Examples
* http://media.freedomainradio.com/api/?method=QueryPodcasts&tags=anarchism

## ListPodcastFeedItems

### Arguments

* feedSlug
    * podcasts-0-250
    * podcasts-251-500
    * podcasts-501-750
    * podcasts-751-1000
    * podcasts-1001-1250
    * podcasts-1251-1500
    * podcasts-1751-2000
    * podcasts-2001-2250
    * podcasts-2251-2500
    * podcasts-2501-2750
    * podcasts-3000-3250

A correct call will return the following message (Http Code 200) :
```
{
    id: null,
    result: {
        feedTitle: "Podcasts 2900+",
        feedSlug: "podcasts-3001-3250",
        subTitle: "",
        ttl: "",
        description: "",
        summary: "",
        feedLink: "",
        imageURL: "",
        language: "",
        copyright: "",
        category: "",
        explicitRating: "",
        authorID: "52ef3c0975b696803300002a",
        keywordTags: [
            
        ],
        podcasts: [
            {
                num: 2900,
                isActive: true,
                title: "The Truth About Dalai Lama",
                link: "http://cdn.freedomainradio.com/FDR_2900_Truth_About_Dalai_Lama.mp3",
                youTubeURL: "https://www.youtube.com/watch?v=dBH0ywUUx5k",
                date: 1422987060,
                length: 4123,
                fileSize: 49491297,
                description: "Dalai Lama is a title given to the leader and high priest of the Yellow Hat sect of Tibetan Buddhism, who is considered to be the incarnation of the bodhisattva - a human being who has achieved an "enlightened" state - of compassion. Tenzin Gyatso, the main subject of this presentation, is the 14th Dalai Lama and is thought of as a reincarnation of his predecessor - the 13th. Buddhism originated from the Buddha, a prince in northeastern India, who abandoned the ruling class in search of a way to end the cycle of reincarnation - which was a core principle in Indian hinduism - and thus overcome human suffering. What is the truth about Dalai Lama? Sources: http://www.fdrurl.com/dalai-lama",
                isPublished: true,
                timestamps: "",
                podcastID: "54d10fc80868ce23778b5ca7",
                urls: [
                    {
                        urlType: "youtube",
                        value: "https://www.youtube.com/watch?v=dBH0ywUUx5k"
                    },
                    {
                        urlType: "audio",
                        value: "http://cdn.freedomainradio.com/FDR_2900_Truth_About_Dalai_Lama.mp3"
                    },
                    {
                        urlType: "vimeo",
                        value: null
                    },
                    {
                        urlType: "dailymotion",
                        value: null
                    }
                ],
                author: {
                    name: "Stefan Molyneux",
                    email: "host@freedomainradio.com",
                    website: "http://www.freedomainradio.com/"
                },
                tags: [
                    {
                        tagName: "buddhism",
                        tagID: "530ae72f75b6961025000a73"
                    },
                    {
                        tagName: "dalai-lama",
                        tagID: "54d10fa00868ce25778b5c80"
                    },
                    {
                        tagName: "the-truth-about",
                        tagID: "5382c1bb0868ce063d8b7988"
                    }
                ],
                transcripts: [
                    
                ]
            },
            ...
        ]
    }
}
```  

An incorrect *feedSlug* will give the following message (Http Code 200) :
```
{
  id: null,
  error: {
    errorName: "PodcastFeedNotFound",
    errorMessage: "Podcast feed not found with slug "######"
  }
}
```

### Examples
* http://media.freedomainradio.com/api/?method=ListPodcastFeedItems&feedSlug=podcasts-3001-3250