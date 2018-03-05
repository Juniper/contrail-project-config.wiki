For every review (verified by Zuulv3), there are artefacts available in the internal network.

## Packages
Packages are available at [ci-repo](http://ci-repo.englab.juniper.net/pulp/repos/). Every review creates a directory in format `$review_id-$patchset_no` (e.g. `37779-10`) which includes `Packages` dir. All packages are listed alphabetically and you can download them manually. You can also use full URL as yum repo:
```
[foo]
name=Foo
baseurl=http://ci-repo.englab.juniper.net/pulp/repos/37779-10/
enabled=1
gpgcheck=0
```

## Containers (microservices)