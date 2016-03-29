# General #
[SQLPro for MSSQL](http://macsqlclient.com) and [SQLPro Studio](http://www.sqlprostudio.com) both use the [LGPL](http://www.gnu.org/licenses/old-licenses/lgpl-2.1.en.html) component [FreeTDS](http://freetds.org). This page how you can use the FreeTDS yourself.

## How to configure FreeTDS ##
### The easy way ###
The quickest way to get FreeTDS running on your system is via [homebrew](http://brew.sh). You can install FreeTDS by using the following script:

1. `/usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"`
2. `brew install freetds`

At this point, the FreeTDS component is now available on your system.

### Building via Xcode ###

## How to replace FreeTDS.dylib in SQLPro ##
If you would like to use your own copy of FreeTDS.dylib in SQLPro, you may use the following steps.

1. You must request an unsigned build of the specific product from kyle @ hankinsoft.com. An unsigned build is required as the FreeTDS.dylib which you have build will not have a valid signature for use with SQLPro.
2. Navigate to the `` path in the SQLPro.app. Here you will find the FreeTDS.dylib which is bundled with SQLPro.