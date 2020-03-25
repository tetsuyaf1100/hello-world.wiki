### tmux サンプル

```
#!/bin/bash
tmux split-window -v -p 30
tmux split-window -h -p 66
tmux split-window -h -p 50
```

### rpm build サンプル
```
#!/bin/bash +x

# show usage
if [ $# -lt 1 ]; then
  echo "usage: $0 SPEC_FILES"
  exit 0
fi

SPEC_FILES=$*

for specfile in $SPEC_FILES; do
  rpmbuild -D "_topdir ${PWD}/rpmbuild" -ba "$specfile"
done
```


### wheel build サンプル
```
#!/bin/bash

# show usage
if [ $# -lt 2 ]; then
  echo "usage: $0 TARGET_PRODUCT TARGET_BRANCH REQUIREMENTS"
  exit 0
fi

TARGET_PRODUCT=$1; shift
TARGET_BRANCH=$1; shift
REQUIREMENTS=$*

GIT_CLONE_URL=""
EXTRA_INDEX_URL=""
PYTHON_EXE="/usr/bin/python3"
VIRTUALENV_NAME="venv"

unset PIP_INDEX_URL
export PIP_TRUSTED_HOST=""

export PYCURL_SSL_LIBRARY=""

. "$(command -v virtualenvwrapper.sh)"

git clone "${GIT_CLONE_URL}" -b "${TARGET_BRANCH}"
cd "${TARGET_PRODUCT}" || exit

mkvirtualenv --clear --no-download -p "${PYTHON_EXE}" "${VIRTUALENV_NAME}"

mkdir pkgs

for REQUIREMENT in $REQUIREMENTS; do
  pip download -d ./pkgs -r "${REQUIREMENT}" --extra-index-url ${EXTRA_INDEX_URL} || exit 1
  pip install -r "${REQUIREMENT}" --no-index -f pkgs || exit 1
  pip wheel --no-index --no-deps -w ./wheelhouse ./pkgs/*
done

```



