1. check out tag (e.g., v2.10.0)
1. in [source/_config.yml](https://github.com/patternfly/patternfly-toolkit/blob/master/source/_config.yml#L5), change the value of baseurl from '/' to tag value (e.g., '/2.10.0/')
1. run `grunt build`
1. copy the resulting `source/_site/` folder to another location (like your desktop) and rename it to the corresponding tag value (e.g., 2.10.0)
1. check out master or create a dev branch based on master
1. in [source/_config.yml](https://github.com/patternfly/patternfly-toolkit/blob/master/source/_config.yml#L5), set baseurl back to '/'
1. copy renamed folder to `source/`
1. commit changes (should be the addition of the new folder and its contents)

**Important:**  for this to work, all href and src attribute values contained within `source/` must start with {{ site.baseurl }}.