Go dependencies are managed using [govendor](https://github.com/kardianos/govendor). For govendor to work it is necessary that the mesos_export repository be checked out in subfolder of `GOPATH`. To set up a fresh `GOPATH` you may follow these instructions:

```sh
mkdir -p /tmp/some/gopath/src
cd /tmp/some/gopath/src
export GOPATH=/tmp/some/gopath
go get -u github.com/kardianos/govendor

git clone https://github.com/mesosphere/mesos_exporter
cd mesos_exporter
$GOPATH/bin/govendor list

```