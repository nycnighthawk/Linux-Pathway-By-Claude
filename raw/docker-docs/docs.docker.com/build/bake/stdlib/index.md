---
{"title": "Bake standard library functions", "url": "https://docs.docker.com/build/bake/stdlib/", "retrieved": "2026-12-02", "license": "Apache-2.0"}
---

# docker-bake.hcl
target "webapp-dev" {
  dockerfile = "Dockerfile.webapp"
  tags = ["docker.io/username/webapp:latest"]
  args = {
    val = "${absolute(-42)}" # => 42
  }
}
```

## [`add`](#add) {#add .flex .items-center .gap-2}

``` {.chroma tabindex="0"}
# docker-bake.hcl
target "webapp-dev" {
  dockerfile = "Dockerfile.webapp"
  tags = ["docker.io/username/webapp:latest"]
  args = {
    result = "${add(123, 1)}" # => 124
  }
}
```

## [`and`](#and) {#and .flex .items-center .gap-2}

``` {.chroma tabindex="0"}
# docker-bake.hcl
target "webapp-dev" {
  dockerfile = "Dockerfile.webapp"
  tags = ["docker.io/username/webapp:latest"]
  args = {
    result = "${and(true, false)}" # => false
  }
}
```

## [`base64decode`](#base64decode) {#base64decode .flex .items-center .gap-2}

``` {.chroma tabindex="0"}
# docker-bake.hcl
target "webapp-dev" {
  dockerfile = "Dockerfile.webapp"
  tags = ["docker.io/username/webapp:latest"]
  args = {
    decoded = "${base64decode("SGVsbG8=")}" # => "Hello"
  }
}
```

## [`base64encode`](#base64encode) {#base64encode .flex .items-center .gap-2}

``` {.chroma tabindex="0"}
# docker-bake.hcl
target "webapp-dev" {
  dockerfile = "Dockerfile.webapp"
  tags = ["docker.io/username/webapp:latest"]
  args = {
    encoded = "${base64encode("Hello")}" # => "SGVsbG8="
  }
}
```

## [`basename`](#basename) {#basename .flex .items-center .gap-2}

``` {.chroma tabindex="0"}
# docker-bake.hcl
target "webapp-dev" {
  dockerfile = "Dockerfile.webapp"
  tags = ["docker.io/username/webapp:latest"]
  args = {
    file = "${basename("/usr/local/bin/docker")}" # => "docker"
  }
}
```

## [`bcrypt`](#bcrypt) {#bcrypt .flex .items-center .gap-2}

``` {.chroma tabindex="0"}
# docker-bake.hcl
target "webapp-dev" {
  dockerfile = "Dockerfile.webapp"
  tags = ["docker.io/username/webapp:latest"]
  args = {
    hash = "${bcrypt("mypassword")}" # => "$2a$10$..."
  }
}
```

## [`byteslen`](#byteslen) {#byteslen .flex .items-center .gap-2}

``` {.chroma tabindex="0"}
# docker-bake.hcl
target "webapp-dev" {
  dockerfile = "Dockerfile.webapp"
  tags = ["docker.io/username/webapp:latest"]
  args = {
    length = "${byteslen("Docker")}" # => 6
  }
}
```

## [`bytesslice`](#bytesslice) {#bytesslice .flex .items-center .gap-2}

``` {.chroma tabindex="0"}
# docker-bake.hcl
target "webapp-dev" {
  dockerfile = "Dockerfile.webapp"
  tags = ["docker.io/username/webapp:latest"]
  args = {
    part = "${bytesslice("Docker", 0, 3)}" # => "Doc"
  }
}
```

## [`can`](#can) {#can .flex .items-center .gap-2}

``` {.chroma tabindex="0"}
# docker-bake.hcl
target "webapp-dev" {
  dockerfile = "Dockerfile.webapp"
  tags = ["docker.io/username/webapp:latest"]
  args = {
    safe = "${can(parseint("123", 10))}" # => true
  }
}
```

## [`ceil`](#ceil) {#ceil .flex .items-center .gap-2}

``` {.chroma tabindex="0"}
# docker-bake.hcl
target "webapp-dev" {
  dockerfile = "Dockerfile.webapp"
  tags = ["docker.io/username/webapp:latest"]
  args = {
    rounded = "${ceil(3.14)}" # => 4"
  }
}
```

## [`chomp`](#chomp) {#chomp .flex .items-center .gap-2}

``` {.chroma tabindex="0"}
# docker-bake.hcl
target "webapp-dev" {
  dockerfile = "Dockerfile.webapp"
  tags = ["docker.io/username/webapp:latest"]
  args = {
    result = "${chomp("Hello\n\n")}" # => "Hello"
  }
}
```

## [`chunklist`](#chunklist) {#chunklist .flex .items-center .gap-2}

``` {.chroma tabindex="0"}
# docker-bake.hcl
target "webapp-dev" {
  dockerfile = "Dockerfile.webapp"
  tags = ["docker.io/username/webapp:latest"]
  args = {
    result = "${chunklist([1,2,3,4,5], 2)}"     # => [[1,2],[3,4],[5]]
  }
}
```

## [`cidrhost`](#cidrhost) {#cidrhost .flex .items-center .gap-2}

``` {.chroma tabindex="0"}
# docker-bake.hcl
target "webapp-dev" {
  dockerfile = "Dockerfile.webapp"
  tags = ["docker.io/username/webapp:latest"]
  args = {
    result = "${cidrhost("10.0.0.0/16", 5)}"   # => "10.0.0.5"
  }
}
```

## [`cidrnetmask`](#cidrnetmask) {#cidrnetmask .flex .items-center .gap-2}

``` {.chroma tabindex="0"}
# docker-bake.hcl
target "webapp-dev" {
  dockerfile = "Dockerfile.webapp"
  tags = ["docker.io/username/webapp:latest"]
  args = {
    mask = "${cidrnetmask("10.0.0.0/16")}"     # => "255.255.0.0"
  }
}
```

## [`cidrsubnet`](#cidrsubnet) {#cidrsubnet .flex .items-center .gap-2}

``` {.chroma tabindex="0"}
# docker-bake.hcl
target "webapp-dev" {
  dockerfile = "Dockerfile.webapp"
  tags = ["docker.io/username/webapp:latest"]
  args = {
    subnet = "${cidrsubnet("10.0.0.0/16", 4, 2)}" # => "10.0.32.0/20"
  }
}
```

## [`cidrsubnets`](#cidrsubnets) {#cidrsubnets .flex .items-center .gap-2}

``` {.chroma tabindex="0"}
# docker-bake.hcl
target "webapp-dev" {
  dockerfile = "Dockerfile.webapp"
  tags = ["docker.io/username/webapp:latest"]
  args = {
    subs = "${cidrsubnets("10.0.0.0/16", 4, 4)}" # => ["10.0.0.0/20","10.0.16.0/20",...]
  }
}
```

## [`coalesce`](#coalesce) {#coalesce .flex .items-center .gap-2}

``` {.chroma tabindex="0"}
# docker-bake.hcl
target "webapp-dev" {
  dockerfile = "Dockerfile.webapp"
  tags = ["docker.io/username/webapp:latest"]
  args = {
    first = "${coalesce(null, "", "docker")}"  # => "docker"
  }
}
```

## [`coalescelist`](#coalescelist) {#coalescelist .flex .items-center .gap-2}

``` {.chroma tabindex="0"}
# docker-bake.hcl
target "webapp-dev" {
  dockerfile = "Dockerfile.webapp"
  tags = ["docker.io/username/webapp:latest"]
  args = {
    first = "${coalescelist([], [1,2], [3])}" # => [1,2]
  }
}
```

## [`compact`](#compact) {#compact .flex .items-center .gap-2}

``` {.chroma tabindex="0"}
# docker-bake.hcl
target "webapp-dev" {
  dockerfile = "Dockerfile.webapp"
  tags = ["docker.io/username/webapp:latest"]
  args = {
    list = "${compact(["a", "", "b", ""])}" # => ["a","b"]
  }
}
```

## [`concat`](#concat) {#concat .flex .items-center .gap-2}

``` {.chroma tabindex="0"}
# docker-bake.hcl
target "webapp-dev" {
  dockerfile = "Dockerfile.webapp"
  tags = ["docker.io/username/webapp:latest"]
  args = {
    list = "${concat([1,2],[3,4])}" # => [1,2,3,4]
  }
}
```

## [`contains`](#contains) {#contains .flex .items-center .gap-2}

``` {.chroma tabindex="0"}
# docker-bake.hcl
target "webapp-dev" {
  dockerfile = "Dockerfile.webapp"
  tags = ["docker.io/username/webapp:latest"]
  args = {
    check = "${contains([1,2,3], 2)}" # => true
  }
}
```

## [`convert`](#convert) {#convert .flex .items-center .gap-2}

``` {.chroma tabindex="0"}
# docker-bake.hcl
target "webapp-dev" {
  dockerfile = "Dockerfile.webapp"
  tags = ["docker.io/username/webapp:latest"]
  args = {
    result = "${convert("42", number)}" # => 42
  }
}
```

## [`csvdecode`](#csvdecode) {#csvdecode .flex .items-center .gap-2}

``` {.chroma tabindex="0"}
# docker-bake.hcl
target "webapp-dev" {
  dockerfile = "Dockerfile.webapp"
  tags = ["docker.io/username/webapp:latest"]
  args = {
    data = "${csvdecode("name,age\nAlice,30\nBob,40")}" # => [{"name":"Alice","age":"30"},{"name":"Bob","age":"40"}]
  }
}
```

## [`dirname`](#dirname) {#dirname .flex .items-center .gap-2}

``` {.chroma tabindex="0"}
# docker-bake.hcl
target "webapp-dev" {
  dockerfile = "Dockerfile.webapp"
  tags = ["docker.io/username/webapp:latest"]
  args = {
    dir = "${dirname("/usr/local/bin/docker")}" # => "/usr/local/bin"
  }
}
```

## [`distinct`](#distinct) {#distinct .flex .items-center .gap-2}

``` {.chroma tabindex="0"}
# docker-bake.hcl
target "webapp-dev" {
  dockerfile = "Dockerfile.webapp"
  tags = ["docker.io/username/webapp:latest"]
  args = {
    result = "${distinct([1,2,2,3,3,3])}" # => [1,2,3]
  }
}
```

## [`divide`](#divide) {#divide .flex .items-center .gap-2}

``` {.chroma tabindex="0"}
# docker-bake.hcl
target "webapp-dev" {
  dockerfile = "Dockerfile.webapp"
  tags = ["docker.io/username/webapp:latest"]
  args = {
    result = "${divide(10, 2)}" # => 5
  }
}
```

## [`element`](#element) {#element .flex .items-center .gap-2}

``` {.chroma tabindex="0"}
# docker-bake.hcl
target "webapp-dev" {
  dockerfile = "Dockerfile.webapp"
  tags = ["docker.io/username/webapp:latest"]
  args = {
    val = "${element(["a","b","c"], 1)}" # => "b"
  }
}
```

## [`equal`](#equal) {#equal .flex .items-center .gap-2}

``` {.chroma tabindex="0"}
# docker-bake.hcl
target "webapp-dev" {
  dockerfile = "Dockerfile.webapp"
  tags = ["docker.io/username/webapp:latest"]
  args = {
    check = "${equal(2, 2)}" # => true
  }
}
```

## [`flatten`](#flatten) {#flatten .flex .items-center .gap-2}

``` {.chroma tabindex="0"}
# docker-bake.hcl
target "webapp-dev" {
  dockerfile = "Dockerfile.webapp"
  tags = ["docker.io/username/webapp:latest"]
  args = {
    flat = "${flatten([[1,2],[3,4],[5]])}" # => [1,2,3,4,5]
  }
}
```

## [`floor`](#floor) {#floor .flex .items-center .gap-2}

``` {.chroma tabindex="0"}
# docker-bake.hcl
target "webapp-dev" {
  dockerfile = "Dockerfile.webapp"
  tags = ["docker.io/username/webapp:latest"]
  args = {
    result = "${floor(3.99)}" # => 3
  }
}
```

## [`format`](#format) {#format .flex .items-center .gap-2}

``` {.chroma tabindex="0"}
# docker-bake.hcl
target "webapp-dev" {
  dockerfile = "Dockerfile.webapp"
  tags = ["docker.io/username/webapp:latest"]
  args = {
    result = "${format("Hello, %s!", "World")}" # => "Hello, World!"
  }
}
```

## [`formatdate`](#formatdate) {#formatdate .flex .items-center .gap-2}

> Warning
>
> Deprecated: use `formattimestamp` instead. `formatdate` only accepts RFC3339 timestamp strings.

``` {.chroma tabindex="0"}
# docker-bake.hcl
target "webapp-dev" {
  dockerfile = "Dockerfile.webapp"
  tags = ["docker.io/username/webapp:latest"]
  args = {
    date = "${formatdate("YYYY-MM-DD", "2025-09-16T12:00:00Z")}" # => "2025-09-16"
  }
}
```

## [`formattimestamp`](#formattimestamp) {#formattimestamp .flex .items-center .gap-2}

Formats either an RFC3339 timestamp string or a unix timestamp integer. The special format `X` returns the unix timestamp in seconds.

``` {.chroma tabindex="0"}
# docker-bake.hcl
variable "SOURCE_DATE_EPOCH" {
  type    = number
  default = formattimestamp("X", "2015-10-21T00:00:00Z") # => 1445385600
}

target "default" {
  dockerfile = "Dockerfile"
  labels = {
    "org.opencontainers.image.created" = formattimestamp("YYYY-MM-DD'T'hh:mm:ssZ", SOURCE_DATE_EPOCH) # => "2015-10-21T00:00:00Z"
  }
  args = {
    build_date = formattimestamp("YYYY-MM-DD", "2025-09-16T12:00:00Z") # => "2025-09-16"
  }
}
```

## [`formatlist`](#formatlist) {#formatlist .flex .items-center .gap-2}

``` {.chroma tabindex="0"}
# docker-bake.hcl
target "webapp-dev" {
  dockerfile = "Dockerfile.webapp"
  tags = ["docker.io/username/webapp:latest"]
  args = {
    list = "${formatlist("Hi %s", ["Alice", "Bob"])}" # => ["Hi Alice","Hi Bob"]
  }
}
```

## [`greaterthan`](#greaterthan) {#greaterthan .flex .items-center .gap-2}

``` {.chroma tabindex="0"}
# docker-bake.hcl
target "webapp-dev" {
  dockerfile = "Dockerfile.webapp"
  tags = ["docker.io/username/webapp:latest"]
  args = {
    result = "${greaterthan(2, 5)}" # => true
  }
}
```

## [`greaterthanorequalto`](#greaterthanorequalto) {#greaterthanorequalto .flex .items-center .gap-2}

``` {.chroma tabindex="0"}
# docker-bake.hcl
target "webapp-dev" {
  dockerfile = "Dockerfile.webapp"
  tags = ["docker.io/username/webapp:latest"]
  args = {
    result = "${greaterthanorequalto(5, 5)}" # => true
  }
}
```

## [`hasindex`](#hasindex) {#hasindex .flex .items-center .gap-2}

``` {.chroma tabindex="0"}
# docker-bake.hcl
target "webapp-dev" {
  dockerfile = "Dockerfile.webapp"
  tags = ["docker.io/username/webapp:latest"]
  args = {
    exists = "${hasindex([10, 20, 30], 1)}"  # => true
    missing = "${hasindex([10, 20, 30], 5)}" # => false
  }
}
```

## [`homedir`](#homedir) {#homedir .flex .items-center .gap-2}

``` {.chroma tabindex="0"}
# docker-bake.hcl
target "webapp-dev" {
  dockerfile = "Dockerfile.webapp"
  tags = ["docker.io/username/webapp:latest"]
  args = {
    home = "${homedir()}" # => e.g., "/home/user"
  }
}
```

## [`indent`](#indent) {#indent .flex .items-center .gap-2}

``` {.chroma tabindex="0"}
# docker-bake.hcl
target "webapp-dev" {
  dockerfile = "Dockerfile.webapp"
  tags = ["docker.io/username/webapp:latest"]
  args = {
    text = "${indent(4, "Hello\nWorld")}" 
    # => "    Hello\n    World"
  }
}
```

## [`index`](#index) {#index .flex .items-center .gap-2}

``` {.chroma tabindex="0"}
# docker-bake.hcl
target "webapp-dev" {
  dockerfile = "Dockerfile.webapp"
  tags = ["docker.io/username/webapp:latest"]
  args = {
    val = "${index({foo = "bar", baz = "qux"}, "baz")}" # => "qux"
  }
}
```

## [`indexof`](#indexof) {#indexof .flex .items-center .gap-2}

``` {.chroma tabindex="0"}
# docker-bake.hcl
target "webapp-dev" {
  dockerfile = "Dockerfile.webapp"
  tags = ["docker.io/username/webapp:latest"]
  args = {
    pos = "${indexof(["a","b","c"], "b")}" # => 1
  }
}
```

## [`int`](#int) {#int .flex .items-center .gap-2}

``` {.chroma tabindex="0"}
# docker-bake.hcl
target "webapp-dev" {
  dockerfile = "Dockerfile.webapp"
  tags = ["docker.io/username/webapp:latest"]
  args = {
    number = "${int(3.75)}" # => 3
  }
}
```

## [`join`](#join) {#join .flex .items-center .gap-2}

``` {.chroma tabindex="0"}
# docker-bake.hcl
target "webapp-dev" {
  dockerfile = "Dockerfile.webapp"
  tags = ["docker.io/username/webapp:latest"]
  args = {
    csv = "${join(",", ["a","b","c"])}" # => "a,b,c"
  }
}
```

## [`jsondecode`](#jsondecode) {#jsondecode .flex .items-center .gap-2}

``` {.chroma tabindex="0"}
# docker-bake.hcl
target "webapp-dev" {
  dockerfile = "Dockerfile.webapp"
  tags = ["docker.io/username/webapp:latest"]
  args = {
    obj = "${jsondecode("{\"name\":\"Docker\",\"stars\":5}")}" # => {"name":"Docker","stars":5}
  }
}
```

## [`jsonencode`](#jsonencode) {#jsonencode .flex .items-center .gap-2}

``` {.chroma tabindex="0"}
# docker-bake.hcl
target "webapp-dev" {
  dockerfile = "Dockerfile.webapp"
  tags = ["docker.io/username/webapp:latest"]
  args = {
    str = "${jsonencode({name="Docker", stars=5})}" # => "{\"name\":\"Docker\",\"stars\":5}"
  }
}
```

## [`keys`](#keys) {#keys .flex .items-center .gap-2}

``` {.chroma tabindex="0"}
# docker-bake.hcl
target "webapp-dev" {
  dockerfile = "Dockerfile.webapp"
  tags = ["docker.io/username/webapp:latest"]
  args = {
    list = "${keys({foo = 1, bar = 2, baz = 3})}" 
    # => ["bar","baz","foo"] (sorted order)
  }
}
```

## [`length`](#length) {#length .flex .items-center .gap-2}

``` {.chroma tabindex="0"}
# docker-bake.hcl
target "webapp-dev" {
  dockerfile = "Dockerfile.webapp"
  tags = ["docker.io/username/webapp:latest"]
  args = {
    size = "${length([1,2,3,4])}" # => 4
  }
}
```

## [`lessthan`](#lessthan) {#lessthan .flex .items-center .gap-2}

``` {.chroma tabindex="0"}
# docker-bake.hcl
target "webapp-dev" {
  dockerfile = "Dockerfile.webapp"
  tags = ["docker.io/username/webapp:latest"]
  args = {
    result = "${lessthan(10, 3)}" # => false
  }
}
```

## [`lessthanorequalto`](#lessthanorequalto) {#lessthanorequalto .flex .items-center .gap-2}

``` {.chroma tabindex="0"}
# docker-bake.hcl
target "webapp-dev" {
  dockerfile = "Dockerfile.webapp"
  tags = ["docker.io/username/webapp:latest"]
  args = {
    result = "${lessthanorequalto(5, 7)}" # => true
  }
}
```

## [`log`](#log) {#log .flex .items-center .gap-2}

``` {.chroma tabindex="0"}
# docker-bake.hcl
target "webapp-dev" {
  dockerfile = "Dockerfile.webapp"
  tags = ["docker.io/username/webapp:latest"]
  args = {
    val = "${log(100, 10)}" # => 2
  }
}
```

## [`lookup`](#lookup) {#lookup .flex .items-center .gap-2}

``` {.chroma tabindex="0"}
# docker-bake.hcl
target "webapp-dev" {
  dockerfile = "Dockerfile.webapp"
  tags = ["docker.io/username/webapp:latest"]
  args = {
    found    = "${lookup({a="apple", b="banana"}, "a", "none")}" # => "apple"
    fallback = "${lookup({a="apple", b="banana"}, "c", "none")}" # => "none"
  }
}
```

## [`lower`](#lower) {#lower .flex .items-center .gap-2}

``` {.chroma tabindex="0"}
# docker-bake.hcl
target "webapp-dev" {
  dockerfile = "Dockerfile.webapp"
  tags = ["docker.io/username/webapp:latest"]
  args = {
    val = "${lower("HELLO")}" # => "hello"
  }
}
```

## [`max`](#max) {#max .flex .items-center .gap-2}

``` {.chroma tabindex="0"}
# docker-bake.hcl
target "webapp-dev" {
  dockerfile = "Dockerfile.webapp"
  tags = ["docker.io/username/webapp:latest"]
  args = {
    result = "${max(3, 9, 7)}" # => 9
  }
}
```

## [`md5`](#md5) {#md5 .flex .items-center .gap-2}

``` {.chroma tabindex="0"}
# docker-bake.hcl
target "webapp-dev" {
  dockerfile = "Dockerfile.webapp"
  tags = ["docker.io/username/webapp:latest"]
  args = {
    hash = "${md5("docker")}" # => "597dd5f6a..." (hex string)
  }
}
```

## [`merge`](#merge) {#merge .flex .items-center .gap-2}

``` {.chroma tabindex="0"}
# docker-bake.hcl
target "webapp-dev" {
  dockerfile = "Dockerfile.webapp"
  tags = ["docker.io/username/webapp:latest"]
  args = {
    combined = "${merge({a=1, b=2}, {b=3, c=4})}" # => {a=1, b=3, c=4}
  }
}
```

## [`min`](#min) {#min .flex .items-center .gap-2}

``` {.chroma tabindex="0"}
# docker-bake.hcl
target "webapp-dev" {
  dockerfile = "Dockerfile.webapp"
  tags = ["docker.io/username/webapp:latest"]
  args = {
    result = "${min(3, 9, 7)}" # => 3
  }
}
```

## [`modulo`](#modulo) {#modulo .flex .items-center .gap-2}

``` {.chroma tabindex="0"}
# docker-bake.hcl
target "webapp-dev" {
  dockerfile = "Dockerfile.webapp"
  tags = ["docker.io/username/webapp:latest"]
  args = {
    result = "${modulo(10, 3)}" # => 1
  }
}
```

## [`multiply`](#multiply) {#multiply .flex .items-center .gap-2}

``` {.chroma tabindex="0"}
# docker-bake.hcl
target "webapp-dev" {
  dockerfile = "Dockerfile.webapp"
  tags = ["docker.io/username/webapp:latest"]
  args = {
    result = "${multiply(6, 7)}" # => 42
  }
}
```

## [`negate`](#negate) {#negate .flex .items-center .gap-2}

``` {.chroma tabindex="0"}
# docker-bake.hcl
target "webapp-dev" {
  dockerfile = "Dockerfile.webapp"
  tags = ["docker.io/username/webapp:latest"]
  args = {
    result = "${negate(7)}" # => -7
  }
}
```

## [`not`](#not) {#not .flex .items-center .gap-2}

``` {.chroma tabindex="0"}
# docker-bake.hcl
target "webapp-dev" {
  dockerfile = "Dockerfile.webapp"
  tags = ["docker.io/username/webapp:latest"]
  args = {
    result = "${not(true)}" # => false
  }
}
```

## [`notequal`](#notequal) {#notequal .flex .items-center .gap-2}

``` {.chroma tabindex="0"}
# docker-bake.hcl
target "webapp-dev" {
  dockerfile = "Dockerfile.webapp"
  tags = ["docker.io/username/webapp:latest"]
  args = {
    result = "${notequal(4, 5)}" # => true
  }
}
```

## [`or`](#or) {#or .flex .items-center .gap-2}

``` {.chroma tabindex="0"}
# docker-bake.hcl
target "webapp-dev" {
  dockerfile = "Dockerfile.webapp"
  tags = ["docker.io/username/webapp:latest"]
  args = {
    result = "${or(true, false)}" # => true
  }
}
```

## [`parseint`](#parseint) {#parseint .flex .items-center .gap-2}

``` {.chroma tabindex="0"}
# docker-bake.hcl
target "webapp-dev" {
  dockerfile = "Dockerfile.webapp"
  tags = ["docker.io/username/webapp:latest"]
  args = {
    result = "${parseint("ff", 16)}" # => 255
  }
}
```

## [`pow`](#pow) {#pow .flex .items-center .gap-2}

``` {.chroma tabindex="0"}
# docker-bake.hcl
target "webapp-dev" {
  dockerfile = "Dockerfile.webapp"
  tags = ["docker.io/username/webapp:latest"]
  args = {
    result = "${pow(3, 2)}" # => 9
  }
}
```

## [`range`](#range) {#range .flex .items-center .gap-2}

``` {.chroma tabindex="0"}
# docker-bake.hcl
target "webapp-dev" {
  dockerfile = "Dockerfile.webapp"
  tags = ["docker.io/username/webapp:latest"]
  args = {
    result = "${range(0, 5)}" # => [0,1,2,3,4]
  }
}
```

## [`regex`](#regex) {#regex .flex .items-center .gap-2}

``` {.chroma tabindex="0"}
# docker-bake.hcl
target "webapp-dev" {
  dockerfile = "Dockerfile.webapp"
  tags = ["docker.io/username/webapp:latest"]
  args = {
    result = "${regex("h.llo", "hello")}" # => "hello"
  }
}
```

## [`regex_replace`](#regex_replace) {#regex_replace .flex .items-center .gap-2}

``` {.chroma tabindex="0"}
# docker-bake.hcl
target "webapp-dev" {
  dockerfile = "Dockerfile.webapp"
  tags = ["docker.io/username/webapp:latest"]
  args = {
    result = "${regex_replace("[0-9]+", "abc123xyz", "NUM")}" # => "abcNUMxyz"
  }
}
```

## [`regexall`](#regexall) {#regexall .flex .items-center .gap-2}

``` {.chroma tabindex="0"}
# docker-bake.hcl
target "webapp-dev" {
  dockerfile = "Dockerfile.webapp"
  tags = ["docker.io/username/webapp:latest"]
  args = {
    result = matches = "${regexall("[a-z]+", "abc123xyz")}" # => ["abc","xyz"]
  }
}
```

## [`replace`](#replace) {#replace .flex .items-center .gap-2}

``` {.chroma tabindex="0"}
# docker-bake.hcl
target "webapp-dev" {
  dockerfile = "Dockerfile.webapp"
  tags = ["docker.io/username/webapp:latest"]
  args = {
    result = "${replace("banana", "na", "--")}" # => "ba-- --"
  }
}
```

## [`reverse`](#reverse) {#reverse .flex .items-center .gap-2}

``` {.chroma tabindex="0"}
# docker-bake.hcl
target "webapp-dev" {
  dockerfile = "Dockerfile.webapp"
  tags = ["docker.io/username/webapp:latest"]
  args = {
    result = "${reverse("stressed")}" # => "desserts"
  }
}
```

## [`reverselist`](#reverselist) {#reverselist .flex .items-center .gap-2}

``` {.chroma tabindex="0"}
# docker-bake.hcl
target "webapp-dev" {
  dockerfile = "Dockerfile.webapp"
  tags = ["docker.io/username/webapp:latest"]
  args = {
    result = "${reverselist([1,2,3])}" # => [3,2,1]
  }
}
```

## [`rsadecrypt`](#rsadecrypt) {#rsadecrypt .flex .items-center .gap-2}

``` {.chroma tabindex="0"}
# docker-bake.hcl
target "webapp-dev" {
  dockerfile = "Dockerfile.webapp"
  tags = ["docker.io/username/webapp:latest"]
  args = {
    result = "${rsadecrypt("eczGaDhXDbOFRZ...", "MIIEowIBAAKCAQEAgUElV5...")}"
  }
}
```

## [`sanitize`](#sanitize) {#sanitize .flex .items-center .gap-2}

``` {.chroma tabindex="0"}
# docker-bake.hcl
target "webapp-dev" {
  dockerfile = "Dockerfile.webapp"
  tags = ["docker.io/username/webapp:latest"]
  args = {
    result = "${sanitize("My App! v1.0")}" # => "My_App__v1_0"
  }
}
```

## [`semvercmp`](#semvercmp) {#semvercmp .flex .items-center .gap-2}

This function checks if a semantic version fits within a set of constraints. See [Checking Version Constraints](https://github.com/Masterminds/semver?tab=readme-ov-file#checking-version-constraints) for details.

``` {.chroma tabindex="0"}
# docker-bake.hcl
variable "ALPINE_VERSION" {
  default = "3.23"
}

target "webapp-dev" {
  dockerfile = "Dockerfile.webapp"
  platforms = semvercmp(ALPINE_VERSION, ">= 3.20") ? [
    "linux/amd64",
    "linux/arm64",
    "linux/riscv64"
  ] : [
    "linux/amd64",
    "linux/arm64"
  ]
}
```

## [`sethaselement`](#sethaselement) {#sethaselement .flex .items-center .gap-2}

``` {.chroma tabindex="0"}
# docker-bake.hcl
target "webapp-dev" {
  dockerfile = "Dockerfile.webapp"
  tags = ["docker.io/username/webapp:latest"]
  args = {
    result = "${sethaselement([1,2,3], 2)}"  # => true
  }
}
```

## [`setintersection`](#setintersection) {#setintersection .flex .items-center .gap-2}

``` {.chroma tabindex="0"}
# docker-bake.hcl
target "webapp-dev" {
  dockerfile = "Dockerfile.webapp"
  tags = ["docker.io/username/webapp:latest"]
  args = {
    result = "${setintersection(["a","b","c"], ["b","c","d"])}" # => ["b","c"]
  }
}
```

## [`setproduct`](#setproduct) {#setproduct .flex .items-center .gap-2}

``` {.chroma tabindex="0"}
# docker-bake.hcl
target "webapp-dev" {
  dockerfile = "Dockerfile.webapp"
  tags = ["docker.io/username/webapp:latest"]
  args = {
    result = "${setproduct(["x","y"], [1,2])}" # => [["x",1],["x",2],["y",1],["y",2]]
  }
}
```

## [`setsubtract`](#setsubtract) {#setsubtract .flex .items-center .gap-2}

``` {.chroma tabindex="0"}
# docker-bake.hcl
target "webapp-dev" {
  dockerfile = "Dockerfile.webapp"
  tags = ["docker.io/username/webapp:latest"]
  args = {
    result = "${setsubtract([1,2,3], [2])}" # => [1,3]
  }
}
```

## [`setsymmetricdifference`](#setsymmetricdifference) {#setsymmetricdifference .flex .items-center .gap-2}

``` {.chroma tabindex="0"}
# docker-bake.hcl
target "webapp-dev" {
  dockerfile = "Dockerfile.webapp"
  tags = ["docker.io/username/webapp:latest"]
  args = {
    result = "${setsymmetricdifference([1,2,3], [3,4])}" # => [1,2,4]
  }
}
```

## [`setunion`](#setunion) {#setunion .flex .items-center .gap-2}

``` {.chroma tabindex="0"}
# docker-bake.hcl
target "webapp-dev" {
  dockerfile = "Dockerfile.webapp"
  tags = ["docker.io/username/webapp:latest"]
  args = {
    result = "${setunion(["a","b"], ["b","c"])}" # => ["a","b","c"]
  }
}
```

## [`sha1`](#sha1) {#sha1 .flex .items-center .gap-2}

``` {.chroma tabindex="0"}
# docker-bake.hcl
target "webapp-dev" {
  dockerfile = "Dockerfile.webapp"
  tags = ["docker.io/username/webapp:latest"]
  args = {
    result = "${sha1("hello")}" # => "aaf4c61d..." (hex)
  }
}
```

## [`sha256`](#sha256) {#sha256 .flex .items-center .gap-2}

``` {.chroma tabindex="0"}
# docker-bake.hcl
target "webapp-dev" {
  dockerfile = "Dockerfile.webapp"
  tags = ["docker.io/username/webapp:latest"]
  args = {
    result = "${sha256("hello")}" # => "2cf24dba..." (hex)
  }
}
```

## [`sha512`](#sha512) {#sha512 .flex .items-center .gap-2}

``` {.chroma tabindex="0"}
# docker-bake.hcl
target "webapp-dev" {
  dockerfile = "Dockerfile.webapp"
  tags = ["docker.io/username/webapp:latest"]
  args = {
    result = "${sha512("hello")}" # => "9b71d224..." (hex)
  }
}
```

## [`signum`](#signum) {#signum .flex .items-center .gap-2}

``` {.chroma tabindex="0"}
# docker-bake.hcl
target "webapp-dev" {
  dockerfile = "Dockerfile.webapp"
  tags = ["docker.io/username/webapp:latest"]
  args = {
    zero = "${signum(0)}"    # => 0
    pos  = "${signum(12)}"   # => 1
    neg  = "${signum(-12)}"  # => -1
  }
}
```

## [`slice`](#slice) {#slice .flex .items-center .gap-2}

``` {.chroma tabindex="0"}
# docker-bake.hcl
target "webapp-dev" {
  dockerfile = "Dockerfile.webapp"
  tags = ["docker.io/username/webapp:latest"]
  args = {
    result = "${slice(["a","b","c","d"], 1, 3)}" # => ["b","c"]
  }
}
```

## [`sort`](#sort) {#sort .flex .items-center .gap-2}

``` {.chroma tabindex="0"}
# docker-bake.hcl
target "webapp-dev" {
  dockerfile = "Dockerfile.webapp"
  tags = ["docker.io/username/webapp:latest"]
  args = {
    result = "${sort(["b","c","a"])}" # => ["a","b","c"]
  }
}
```

## [`split`](#split) {#split .flex .items-center .gap-2}

``` {.chroma tabindex="0"}
# docker-bake.hcl
target "webapp-dev" {
  dockerfile = "Dockerfile.webapp"
  tags = ["docker.io/username/webapp:latest"]
  args = {
    result = "${split(",", "a,b,c")}" # => ["a","b","c"]
  }
}
```

## [`strlen`](#strlen) {#strlen .flex .items-center .gap-2}

``` {.chroma tabindex="0"}
# docker-bake.hcl
target "webapp-dev" {
  dockerfile = "Dockerfile.webapp"
  tags = ["docker.io/username/webapp:latest"]
  args = {
    result = "${strlen("Docker")}" # => 6
  }
}
```

## [`substr`](#substr) {#substr .flex .items-center .gap-2}

``` {.chroma tabindex="0"}
# docker-bake.hcl
target "webapp-dev" {
  dockerfile = "Dockerfile.webapp"
  tags = ["docker.io/username/webapp:latest"]
  args = {
    result = "${substr("abcdef", 2, 3)}" # => "cde"
  }
}
```

## [`subtract`](#subtract) {#subtract .flex .items-center .gap-2}

``` {.chroma tabindex="0"}
# docker-bake.hcl
target "webapp-dev" {
  dockerfile = "Dockerfile.webapp"
  tags = ["docker.io/username/webapp:latest"]
  args = {
    result = "${subtract(10, 3)}" # => 7
  }
}
```

## [`timeadd`](#timeadd) {#timeadd .flex .items-center .gap-2}

``` {.chroma tabindex="0"}
# docker-bake.hcl
target "webapp-dev" {
  dockerfile = "Dockerfile.webapp"
  tags = ["docker.io/username/webapp:latest"]
  args = {
    result = "${timeadd("2025-09-24T12:00:00Z", "1h30m")}" # => "2025-09-24T13:30:00Z"
  }
}
```

## [`timestamp`](#timestamp) {#timestamp .flex .items-center .gap-2}

``` {.chroma tabindex="0"}
# docker-bake.hcl
target "webapp-dev" {
  dockerfile = "Dockerfile.webapp"
  tags = ["docker.io/username/webapp:latest"]
  args = {
    result = "${timestamp()}" # => current RFC3339 time at evaluation
  }
}
```

## [`title`](#title) {#title .flex .items-center .gap-2}

``` {.chroma tabindex="0"}
# docker-bake.hcl
target "webapp-dev" {
  dockerfile = "Dockerfile.webapp"
  tags = ["docker.io/username/webapp:latest"]
  args = {
    result = "${title("hello world-from_docker")}" # => "Hello World-From_Docker"
  }
}
```

## [`trim`](#trim) {#trim .flex .items-center .gap-2}

``` {.chroma tabindex="0"}
# docker-bake.hcl
target "webapp-dev" {
  dockerfile = "Dockerfile.webapp"
  tags = ["docker.io/username/webapp:latest"]
  args = {
    result = "${trim("--hello--", "-")}" # => "hello"
  }
}
```

## [`trimprefix`](#trimprefix) {#trimprefix .flex .items-center .gap-2}

``` {.chroma tabindex="0"}
# docker-bake.hcl
target "webapp-dev" {
  dockerfile = "Dockerfile.webapp"
  tags = ["docker.io/username/webapp:latest"]
  args = {
    result = "${trimprefix("docker-build", "docker-")}" # => "build"
  }
}
```

## [`trimspace`](#trimspace) {#trimspace .flex .items-center .gap-2}

``` {.chroma tabindex="0"}
# docker-bake.hcl
target "webapp-dev" {
  dockerfile = "Dockerfile.webapp"
  tags = ["docker.io/username/webapp:latest"]
  args = {
    result = "${trimspace("   hello   ")}" # => "hello"
  }
}
```

## [`trimsuffix`](#trimsuffix) {#trimsuffix .flex .items-center .gap-2}

``` {.chroma tabindex="0"}
# docker-bake.hcl
target "webapp-dev" {
  dockerfile = "Dockerfile.webapp"
  tags = ["docker.io/username/webapp:latest"]
  args = {
    result = "${trimsuffix("filename.txt", ".txt")}" # => "filename"
  }
}
```

## [`try`](#try) {#try .flex .items-center .gap-2}

``` {.chroma tabindex="0"}
# docker-bake.hcl
target "webapp-dev" {
  dockerfile = "Dockerfile.webapp"
  tags = ["docker.io/username/webapp:latest"]
  args = {
    # First expr errors (invalid hex), second succeeds → returns 255
    val1 = "${try(parseint("zz", 16), parseint("ff", 16))}" # => 255

    # First expr errors (missing key), fallback string is used
    val2 = "${try(index({a="apple"}, "b"), "fallback")}"    # => "fallback"
  }
}
```

## [`unixtimestampparse`](#unixtimestampparse) {#unixtimestampparse .flex .items-center .gap-2}

The returned object has the following attributes:

-   `year` (Number) The year for the unix timestamp.
-   `year_day` (Number) The day of the year for the unix timestamp, in the range 1-365 for non-leap years, and 1-366 in leap years.
-   `day` (Number) The day of the month for the unix timestamp.
-   `month` (Number) The month of the year for the unix timestamp.
-   `month_name` (String) The name of the month for the unix timestamp (ex. \"January\").
-   `weekday` (Number) The day of the week for the unix timestamp.
-   `weekday_name` (String) The name of the day for the unix timestamp (ex. \"Sunday\").
-   `hour` (Number) The hour within the day for the unix timestamp, in the range 0-23.
-   `minute` (Number) The minute offset within the hour for the unix timestamp, in the range 0-59.
-   `second` (Number) The second offset within the minute for the unix timestamp, in the range 0-59.
-   `rfc3339` (String) The RFC3339 format string.
-   `iso_year` (Number) The ISO 8601 year number.
-   `iso_week` (Number) The ISO 8601 week number.

``` {.chroma tabindex="0"}
# docker-bake.hcl
variable "SOURCE_DATE_EPOCH" {
  type    = number
  default = 1690328596
}

target "default" {
  args = {
    SOURCE_DATE_EPOCH = SOURCE_DATE_EPOCH
  }
  labels = {
    "org.opencontainers.image.created" = unixtimestampparse(SOURCE_DATE_EPOCH).rfc3339
  }
}
```

## [`upper`](#upper) {#upper .flex .items-center .gap-2}

``` {.chroma tabindex="0"}
# docker-bake.hcl
target "webapp-dev" {
  dockerfile = "Dockerfile.webapp"
  tags = ["docker.io/username/webapp:latest"]
  args = {
    result = "${upper("hello")}" # => "HELLO"
  }
}
```

## [`urlencode`](#urlencode) {#urlencode .flex .items-center .gap-2}

``` {.chroma tabindex="0"}
# docker-bake.hcl
target "webapp-dev" {
  dockerfile = "Dockerfile.webapp"
  tags = ["docker.io/username/webapp:latest"]
  args = {
    url = "${urlencode("a b=c&d")}" # => "a+b%3Dc%26d"
  }
}
```

## [`uuidv4`](#uuidv4) {#uuidv4 .flex .items-center .gap-2}

``` {.chroma tabindex="0"}
# docker-bake.hcl
target "webapp-dev" {
  dockerfile = "Dockerfile.webapp"
  tags = ["docker.io/username/webapp:latest"]
  args = {
    id = "${uuidv4()}" # => random v4 UUID each evaluation
  }
}
```

## [`uuidv5`](#uuidv5) {#uuidv5 .flex .items-center .gap-2}

``` {.chroma tabindex="0"}
# docker-bake.hcl
target "webapp-dev" {
  dockerfile = "Dockerfile.webapp"
  tags = ["docker.io/username/webapp:latest"]
  args = {
    # Uses the DNS namespace UUID per RFC 4122
    # "6ba7b810-9dad-11d1-80b4-00c04fd430c8"
    id = "${uuidv5("6ba7b810-9dad-11d1-80b4-00c04fd430c8", "example.com")}"
    # => always "9073926b-929f-31c2-abc9-fad77ae3e8eb" for "example.com"
  }
}
```

## [`values`](#values) {#values .flex .items-center .gap-2}

``` {.chroma tabindex="0"}
# docker-bake.hcl
target "webapp-dev" {
  dockerfile = "Dockerfile.webapp"
  tags = ["docker.io/username/webapp:latest"]
  args = {
    vals = "${values({a=1, c=3, b=2})}" # => [1,2,3] (ordered by key: a,b,c)
  }
}
```

## [`zipmap`](#zipmap) {#zipmap .flex .items-center .gap-2}

``` {.chroma tabindex="0"}
# docker-bake.hcl
target "webapp-dev" {
  dockerfile = "Dockerfile.webapp"
  tags = ["docker.io/username/webapp:latest"]
  args = {
    obj = "${zipmap(["name","stars"], ["Docker", 5])}" # => {name="Docker", stars=5}
  }
}
```
