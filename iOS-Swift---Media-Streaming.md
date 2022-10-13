## CocoaUPnP vs. iOS Swift
### Streaming audio from app bundle to a Media Rendering Device via GCDWebServer

This file documents the main steps required to allow you to stream audio files you have added to your app bundle or taken from the user's Files directory (ie, in the case where you aren't just passing a remote audio url to the media renderer, but need to physically stream a file from the device).

I followed the example app in terms of setup for discovery. This code just shows how to:

1. Create PlaybackManager
2. Discover a known media rendering device
3. Prep the Media object
4. Prep the file
5. Create the webservice
6. Stream

```mermaid
graph
A(Create PlaybackManager / Media file object) --> B(Set up delgate callback)
B --> C(Discover devices)
C --> D(Set up a GCDWebService every time a new media item plays)
D --> E(Call 'play' on PlaybackManager)
```

#### Add dependencies 
I added everything via Cocoapods, but GCDWebServer can also be added via Carthage

Podfile: Add the following to your Podfile and run `pod install`

    pod "CocoaUPnP"
    pod "GCDWebServer", "~> 3.0"

 ### PlaybackManager
 This is the swift version of the playback helper in the sample project in this repo
 
    import CocoaUPnP
    
    class PlaybackManager {
    private weak var renderer: UPPMediaRendererDevice?
    private var instanceId: String = "0"
    
    var udn: String {
        renderer?.udn ?? ""
    }
    
    init(renderer: UPPMediaRendererDevice) {
        self.renderer = renderer
    }
    
    func play(item: UPPMediaItem) {
        guard let resource = item.resources?.first else { return }
        
        renderer?.avTransportService()?.setAVTransportURI(resource.resourceURLString, currentURIMetaData: UPPMetadataForItem(item), instanceID: instanceId) { [weak self] avSuccess, avError in
            if avSuccess {
                self?.sendPlayCommand(with: self?.instanceId ?? "")
            } else if let error = avError  {
                print("PlaybackManager. Set avTransport Error in \(error)")
            }
        }
    }
    
    func stop() {
        renderer?.avTransportService()?.stop(withInstanceID: instanceId) { [weak self] stopSuccess, error in
            if error != nil {
                print("PlaybackManager: Failed to stop: \(error)")
            }
            self?.renderer = nil
        }
    }
    
    private func sendPlayCommand(with instanceId: String) {
        renderer?.avTransportService()?.play(withInstanceID: instanceId) { _, playError in
            if let error = playError {
                print("PlaybackManager. Play command error: \(error)")
            }
        }
    }
    }

### Media Object
This is what you stream to the renderer once you have found a renderer and connected. `SoundFile` below is an enum that has url info etc. Not shown in this wiki entry. Just make any enum or struct to serve up urls, titles etc. 

     import CocoaUPnP

     //EDIT - I'm finding with some m4a files, AVURLAsset.duration is 0...so I used the source file time, but it caused very inaccurate times. So I commented out item.durationInSeconds and resource.duration and the media renderer was still able to show the correct time. 

       struct MediaItem {
           func getMediaItem(serverUrl: String, sound: SoundFile) -> UPPMediaItem {
            let item = UPPMediaItem()
            item.itemTitle = sound.title //<String>
            item.objectClass = "object.item.audioItem.musicTrack"
            item.objectID = sound.objectId //<String>
            item.parentID = "1"
            item.durationInSeconds = sound.durationInSeconds // <NSInteger> --> NSInteger(Float(CMTimeGetSeconds(AVURLAsset(url: <SongURL>).duration)).rounded(.towardZero))
            item.isContainer = false
            item.artworkResources = []
            let protocolInfo = "http-get:*:audio/mpeg:DLNA.ORG_PN=MP3;DLNA.ORG_OP=01;DLNA.ORG_CI=0;DLNA.ORG_FLAGS=01700000000000000000000000000000" //May need to manipulate 'audio/mpeg'
            let resource = UPPMediaItemResource()
            resource.protocolInfo = protocolInfo
            resource.resourceURLString = serverUrl
            resource.duration = sound.duration //<String> MM:SS:00 formatted
            item.resources = [resource]
            return item
    }
    }


 ### Device Discovery and Web Service Setup
Import relevant frameworks into your swift file and set up vars

    import CocoaUPnP
    import GCDWebServer
    
    class ViewModel: NSObject {
    private var playbackManager: PlaybackManager? = nil
    private var currentRenderer: UPPMediaRendererDevice?
    private var webServer = GCDWebServer()
    private var timer: Timer?
    private let backgroundQueue = DispatchQueue.global(qos: .userInitiated)

 #### Discovery proceeds as below
 
 Set the file handling the `UPPDiscoveryDelegate` as your delegate. In the code below, I used the viewModel for that. Be sure to call `UPPDiscovery.sharedInstance().removeBrowserObserver(self)` if your app goes to the background. 

    UPPDiscovery.sharedInstance().addBrowserObserver(self)

Start Discovery:

I used the same timer system as the model app.

    // MARK: - Device Discovery
    private func startDiscoveryTimer() {
        timer?.invalidate()
        timer = Timer.scheduledTimer(timeInterval: 5, target: self, selector: #selector(discoverDevices), userInfo: nil, repeats: true)
        timer?.fire()
    }
    
    @objc
    private func discoverDevices() {
        UPPDiscovery.sharedInstance().startBrowsing(forServices: "ssdp:all")
    }

    extension ViewModel: UPPDiscoveryDelegate {
        func discovery(_ discovery: UPPDiscovery, didFind device: UPPBasicDevice) {
            guard let renderer = device as? UPPMediaRendererDevice else { return }
            if renderer.friendlyName == <SpecificRendererName> {
               timer?.invalidate()
               currentRenderer = renderer
            }
        }
        
        func discovery(_ discovery: UPPDiscovery, didRemove device: UPPBasicDevice) {
            //Remove from your code if handling multiple renderers
        }
    }
        

### Streaming via GCDWebServer

`SoundFile` below is an enum that has url info etc. Not shown in this wiki entry. Just make any enum or struct to serve up urls, titles etc. GCDWebServer is **very** thread sensitive. I added the media within the `addDefaultHandler` callback to avoid some fairly random crashes I was getting regarding thread issues.  GDCWebServer pros likely can add something here for other ways to make this work, but this is how I handled it. 

        // MARK: - Selecting Sounds
        func play(_ sound: SoundFile) {
            guard let render = currentRenderer else {
                startDiscoveryTimer()
                return
            }
            
            if playbackManager == nil || playbackManager?.udn != render.udn {
                //Current playback manager is not stopped here, but if you want to stop currently playing music, call stop on the current manager before setting a new one.  
                playbackManager = PlaybackManager(renderer: render)
            }
            
            setUpWebService(sound: sound) { [weak self] isRunning in
                if isRunning, let url = self?.webServer.serverURL {
                    let media = MediaItem().getMediaItem(serverUrl: url.absoluteString, sound: sound)
                    self?.backgroundQueue.async {
                        self?.playbackManager?.play(item: media)
                    }
                }
            }
        }
        
        private func setUpWebService(sound: SoundFile, completion: @escaping ((Bool) -> Void)) {
            
            stopServer()
            
            webServer.addDefaultHandler(forMethod: "GET", request: GCDWebServerRequest.self, processBlock: { request in
                var response: GCDWebServerDataResponse?
                if let soundUrl = sound.soundUrl {
                    do {
                        let soundData = try Data(contentsOf: soundUrl)
                        //If the sound is .m4a, seems using mimeType "audio/mp4" works better than audio/m4a 
                        response = GCDWebServerDataResponse(data: soundData, contentType: sound.mimeType)
                    } catch {
                        completion(false)
                    }
                }
                return response ?? GCDWebServerDataResponse(statusCode: 401)
            })
            
            webServer.start(withPort: 8080, bonjourName: "GCD Web Server")
            return completion(webServer.isRunning)
        }
        
        private func stopServer() {
            if webServer.isRunning {
                webServer.stop()
            }
        }

