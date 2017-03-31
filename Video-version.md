Video Player Documentation
1. Head element
Add this lines to the <HEAD> section of your web
<meta charset="utf-8" />
<!-- basic encoding of your web, we recommend utf-8 -->

<meta name="viewport" content="width=device-width, initial-scale=1.0, user-scalable=no">
<!-- turning your web to "mobile mode" when is on mobile browser -->

<meta http-equiv="X-UA-Compatible" content="IE=edge" />
<!-- IE compatibility -->

<meta http-equiv="no-cache">
<meta http-equiv='cache-control' content='no-cache'>
<meta http-equiv='expires' content='0'>
<meta http-equiv='pragma' content='no-cache'>
<!-- preventing caching the player - to avoid problems -->

<link rel="stylesheet" href="assets/css/video.min.css" />
<!-- path to the css file of player -->

<link href='https://fonts.googleapis.com/css?family=Roboto:300,400&subset=latin,latin-ext' rel='stylesheet' type='text/css'>
<!-- path to the font in google fonts -->


2. Player HTML body
Add lines from index.html file to place where you want to have player
CODE STARTS AT


<!------------------------Yio Player START-------------------------->

AND ENDS AT


<!------------------------Yio Player END-------------------------->

3. Folders
Add folders with videos or images to your project

4. Customization/JavaScript
Add these lines right before the </body> tag
<script type="application/javascript" src="assets/js/jquery-2.2.4.min.js"></script>
<script type="application/javascript" src="assets/js/video.min.js"></script>
<!-- links to jQuery library and javascript file of the player -->
<!-- NOTE !!! type must be application/javascript because of the Internet Explorer -->

<script>

var player = {
// main configuration of the player

    width: '640px',
    // player width - if player is for iframe, type 100%

    height: '360px',
    // player height - if player is for iframe, type 100%

    assets_url: 'assets/',
    // custom base folder for images or other assets

    title: 'This is title of this demo preview',
    // video title - text in caption of player

    poster: 'assets/images/poster.png',
    // poster - image seen before playing video

    watermark: 'assets/images/logo.png',
    // watermark - source image

    advert: 'videos/4643543-720.mp4',
    // video advert - source of advert video

    advert_time: 5,
    // video advert - time of advert to skip in seconds - if not, type null or none or comment this line

    advert_image: 'assets/images/poster.png',
    // image/link advert - source of the image

    advert_url: 'http://yioplayer.com',
    // image/link advert - url to website

    color: 'blue',
    // color scheme of the player (blue, red, orange, black, grey, pink, purple, green, yellow, brown)
};

var video_urls = {
// sources of different-quality videos with strict syntax of the files

   1: 'assets/videos/4532518-720.mp4',
   2: 'assets/videos/4532518-480.mp4',
   3: 'assets/videos/4532518-360.mp4',
};

var video_subtitles = {
// sources, labels(titles) and shortcuts of subtitles

   1: {
       src: 'assets/subtitles/en_subtitles.vtt',
       label: 'English',
       lang: 'en',
   },
   2: {
       src: 'assets/subtitles/de_subtitles.vtt',
       label: 'Deutsch',
       lang: 'de',
   },
   3: {
       src: 'assets/subtitles/sk_subtitles.vtt',
       label: 'Slovensky',
       lang: 'sk',
   }
}

</script>

5. Iframe
Add this line to your file with specific source and set dimensions you want
<iframe width="860" height="390" src="iframe.html" frameborder="0" allowfullscreen scrolling="no"></iframe>
DO NOT FORGET to have right paths for images and javascript of player in your project
Everything customizable is in script tag
If you have some questions, write us on email