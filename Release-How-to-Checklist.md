## Checklist for Creating New Release

1. Pre-build the library

    ```bash
    $ python3 build.py
    ```

1. Check the build for missing virtual paths

    ```bash
    $ python3 check.py
    ```

1. Create release branch

1. Update [release notes](https://github.com/OpenSceneryX/Library/blob/develop/support/_releasenotes.html) to include version and date

1. Update ["Enhanced By" logo](https://github.com/OpenSceneryX/Library/blob/develop/support/Enhanced%20by%20Logo.psd) to correct version number, export as PNG and run through [ImageOptim](https://imageoptim.com)

1. Commit release changes, tag and merge release changes back into develop

1. Clean target folder and build library

    ```bash
    $ python3 build.py
    ```

    ENSURE 'y' is selected for 'Build PDF'

1. Use [AWS CLI](https://aws.amazon.com/cli/) to sync the library structure to S3. This is to allow 3D previews on site:

    ```bash
    $ cd builds/x.x.x/OpenSceneryX-x.x.x/
    $ aws s3 sync . s3://opensceneryx/library
    ```

1. Zip the built `OpenSceneryX-x.x.x` folder as `OpenSceneryX-x.x.x.zip`:

    ```bash
    $ export COPYFILE_DISABLE=true
    $ zip -r OpenSceneryX-x.x.x.zip OpenSceneryX-x.x.x
    ```

1. Run [Manifester](https://github.com/OpenSceneryX/Manifester) on built `OpenSceneryX-x.x.x` folder and save `manifest.xml`

1. Zip `manifest.xml` using the command line

    ```bash
    $ zip manifest.xml.zip manifest.xml
    ```

1. Run Packager

    ```bash
    $ python3 package.py
    ```

1. Zip `OpenSceneryX-Website-x.x.x/` and `OpenSceneryX-DeveloperPack-x.x.x/`

    ```bash
    $ zip -r OpenSceneryX-Website-x.x.x.zip OpenSceneryX-Website-x.x.x
    $ zip -r OpenSceneryX-DeveloperPack-x.x.x.zip OpenSceneryX-DeveloperPack-x.x.x
    ```

1. Clear `/new/` and `/old/` on the server

1. Upload `OpenSceneryX-Website-x.x.x.zip` into `/new/`:

    ```bash
    $ scp OpenSceneryX-Website-x.x.x.zip <server>:<path>/new/
    ```

1. Upload the following into AWS S3 Bucket:

    - `OpenSceneryX-DeveloperPack-x.x.x.zip`
    - Monolithic zip file `OpenSceneryX-x.x.x.zip` (give this an obfuscated name)
    - `manifest.xml.zip`

1. Use AWS cli to sync the new repository:

    ```bash
    $ cd OpenSceneryX-x.x.x/
    $ aws s3 sync . s3://opensceneryx/repository
    ```

1. Ensure AWS S3 permissions on the following are public:

    - `OpenSceneryX-DeveloperPack-x.x.x.zip`
    - `manifest.xml.zip`
    - `/library`
    - Monolithic zip file `OpenSceneryX-x.x.x.zip`
    - `/repository`

1. In AWS Cloudfront console, create invalidatation in downloads.opensceneryx.com distribution for:

    ```txt
    /repository/*
    /library/*
    /manifest.xml.zip
    ```

1. Extract website zip on site into `/new/`

    ```bash
    $ unzip OpenSceneryX-Website-x.x.x.zip
    ```

1. Put site into maintenance mode

    ```bash
    $ mv wp/maintenance-disabled wp/.maintenance
    ```

1. Move `/decals/`, `/doc/`, `/extras/`, `/facades/`, `/forests/`, `/lines/`, `/objects/`, `/polygons/`, `/library-sitemap.xml` and `robots.txt` from webroot into `/old/`

    ```bash
    $ mv decals ../old/ && mv doc ../old/ && mv extras ../old/ && mv facades ../old/ && mv forests ../old/ && mv lines ../old/ && mv objects ../old/ && mv polygons ../old/ && mv library-sitemap.xml ../old/ && mv robots.txt ../old/
    ```

1. Move `/new/OpenSceneryX-Website-x.x.x/*` to webroot

1. Ensure `/versioninfo` has the latest information about the installer in it.

1. Correct ownership of folder structure

    ```bash
    $ chown -R apache:apache public_html
    ```

1. Take site out of maintenance mode

    ```bash
    $ mv wp/.maintenance wp/maintenance-disabled
    ```

1. Log into Cloudflare and clear all caches.

1. In AWS console, delete all old versions:

    - `OpenSceneryX-DeveloperPack-y.y.y.zip`
    - `OpenSceneryX-y.y.y-xx.zip`

1. Log in to Google Search Console and resubmit `library-sitemap.xml`

1. Log in to Bing Webmaster tools and resubmit `library-sitemap.xml`

1. Create new section in [release notes](https://github.com/OpenSceneryX/Library/blob/develop/support/_releasenotes.html) for next changes

1. Promotion:

    - Update [x-plane.org Download Manager entry](https://forums.x-plane.org/index.php?/files/file/2226-opensceneryx/)
    - Update first post in [x-plane.org main OpenSceneryX thread](https://forums.x-plane.org/index.php?/forums/topic/25174-opensceneryx-v320-released/)
    - Create a new post in the [x-plane.org 'General' forum](https://forums.x-plane.org/index.php?/forums/forum/1-general-x-plane-forum/) and request transfer to 'News' forum
    - Create a new post in the [thresholdx.net 'OpenSceneryX Announcements' forum](https://forum.thresholdx.net/forum/157-announcements/)
    - Post an article on [opensceneryx.com](https://www.opensceneryx.com)
    - Tweet to [@OpenSceneryX](https://twitter.com/opensceneryx)
    - Facebook to [/OpenSceneryX](https://www.facebook.com/OpenSceneryX) 
    - Reddit to [r/Xplane](https://www.reddit.com/r/Xplane/)
    - Post to [Google Currents](https://plus.google.com/) 

1. Drop `library.txt` into [Backup Library project](https://github.com/aussig/X-Plane-Backup-Library)

1. If any new items are part of a third party library, then create / update the special opensceneryx file within that library in the [Backup Library project](https://github.com/aussig/X-Plane-Backup-Library)