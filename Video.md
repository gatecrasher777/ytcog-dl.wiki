## Video

#### Information Options

    --filename      -f string - supply a filename without path or extension - you can use the placeholders in your filename string,  
                       such as:
                        * ${author}             - channel display name
                        * ${channel}            - channel id of video
                        * ${date}               - YYYYMMDD - published date for video
                        * ${datetime}           - YYYYMMDD HHMMSS - published date & time for video
                        * ${id}                 - video or channel id
                        * ${timestamp}          - unix timestamp - seconds since the epoch, published timestamp for video
                        * ${title}              - video title
                        * ${...}                - you can use any other video info properties
                        The default filename is  "${author}_${datetime}_${title}_${id}"
    
    --path          -p "path/to/download/folder" - defaults to the current directory  
    
    --raw           -R yes|no|only|none - save raw data options 
                        * yes                   - save raw json files  
                        * no                    - skip saving raw json files (default), 
                        * only                  - save only the raw json files (not the video object created by ytcog-dl)
                        * none                  - save nothing
                        

#### Stream Summary Options

    --audioQuality  -a highest|medium|lowest|none - audio quality preference - none for video only - default medium
    
    --container     -C any|mp4|webm|mkv - provide your container preference - default is mkv
    
    --mediaBitrate  -M highest|lowest - prefered bitrate when quality is equal - default: highest
    
    --videoQuality  -v highest|1080p|720p|480p|medium|360p|240p|144p|lowest|none - video quality preference - none for audio only  
                       default: 1080p

#### Download Options

    --audioFormat   -A number - specific audio stream number to download - default: -1 (use preference algorithm and fallback   
                       streams)
    
    --audioQuality  -a highest|medium|lowest|none - audio quality preference - none for video only - default: medium
        
    --container     -C any|mp4|webm|mkv - provide your container preference - default: any
        * any                   - no preference between mp4 (h264 with aac) or webm (vp9 with opus) (default)
        * mp4                   - prefers mp4 codecs to webm codecs when quality is equal
        * webm                  - prefers webm codecs to mp4 codecs when quality is equal 
        * mkv                   - no preference and can additionally allow mixed formats (vp9 with aac) or (mp4 with opus). 
    
    --filename      -f string - supply a filename - you can use the following placeholders in your filename string, 
                       such as:
                        * ${audioCodec}         - aac or opus
                        * ${author}             - channel display name
                        * ${channel}            - channel id of video
                        * ${date}               - YYYYMMDD - published date for video
                        * ${datetime}           - YYYYMMDD HHMMSS - published date & time for video
                        * ${id}                 - video id        
                        * ${timestamp}          - unix timestamp - seconds since the epoch, published timestamp for video
                        * ${title}              - video title
                        * ${videoCodec}         - h264 or vp9
                        * ${videoQuality}       - i.e. 1080p, 360p, etc
                        * ${...}                - you can use any other video/channel/search info properties
                       The default filename is "${author}_${datetime}_${title}_${id}_${videoQuality}_${videoCodec}_${audioCodec}"
    
    --mediaBitrate  -M highest|lowest - prefered bitrate when quality of two streams is equal - default: highest
    
    --metadata      -m author|title|description|keywords|published|comment|key [string] - video property to embed in downloaded file  
                       one or more (i.e. -m author -m title) of  
                        * author          - reflects as AUTHOR in webm/mkv containers, as artist in mp4 containers
                        * title           - reflects as TITLE in webm/mkv containers, as title in mp4 containers
                        * description     - reflects as DESCRIPTION in webm/mkv containers, as description in mp4 containers
                        * keywords        - reflects as KEYWORDS in webm/mkv containers, as synopsis in mp4 containers
                        * published       - reflects as DATE in webm/mkv containers, as date in mp4 containers
                        * comment text    - custom text, reflects as COMMENT in webm/mkv, as comment in mp4 containers
                        * key value       - custom key, custom value. key must be a single word without spaces
                       [string] is required for a comment metadata, and if specified for any other metadata fields its value  
                       will be used to override the fetched video property. 
                       
    --overwrite     -O yes|no - whether to download existing files again.
                        * yes - video will be downloaded again and overwrite the existing file.
                        * no - video downloading will be skipped. (default)
    
    --path          -p string - string should specify the path to the download folder. Defaults to the current directory. 
    
    --videoFormat   -V number - specific video stream to download. Default: -1 (use preference algorithm and fallback streams)
    
    --videoQuality  -v highest|1080p|720p|480p|medium|360p|240p|144p|lowest|none - video quality preference - none for audio only  
                       default 1080p
    
### Examples
