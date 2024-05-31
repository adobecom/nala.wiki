## Examples to run them (you need key and secret for S3):

### For UAR:
```bash
node run.js -c visual -p chrome,ipad,iphone -g uar-screenshots
node libs/screenshot/merge.js screenshots/uar
node libs/screenshot/compare.mjs screenshots/milo
node libs/screenshot/uploads3.js screenshots/uar
```

### For Milo:
```bash
node run.js -c visual -p chrome,ipad,iphone -g milo-screenshots
node libs/screenshot/merge.js screenshots/milo
node libs/screenshot/compare.mjs screenshots/milo
node libs/screenshot/uploads3.js screenshots/milo
```

### For Feds:
```bash
node run.js -c visual -p chrome,ipad,iphone -g feds-screenshots
node libs/screenshot/merge.js screenshots/feds
node libs/screenshot/compare.mjs screenshots/feds
node libs/screenshot/uploads3.js screenshots/feds
```

### For updating the base one, use the command below to clean and run again. This is an example for milo:
```bash
node libs/screenshot/cleans3.js milo screenshots/milo
```

### Result website (Need VPN):
[http://nala-auto.corp.adobe.com/](http://nala-auto.corp.adobe.com/)

### Add SOT screenshots:
[http://nala-auto.corp.adobe.com/imagediff/sot](http://nala-auto.corp.adobe.com/imagediff/sot)

Just add more links if you need in `data/sot/sot-basic.yml`.