The [URL Metrics](https://moz.com/help/guides/moz-api/mozscape/api-reference/url-metrics) service of Mozscape is providing summarized statistical data about given URL address. This library utilizes its functionality by wrapping API service contents in easy to use interface.

## Columns
When a request is made to mozscape URL metrics service a set of required columns is passed to the end-point as a number representing bit field defined by the bitwise sum (logical or), where each column has a bit assigned to it. These values are defined in Mozscape API, so simple workaround is not an option, since these changes should be compatible with the API given. And the closest one is to hardcode precalculated values as strings or to support single column request where is values is defined as string. Both of these options will reduce the quality and functionality of the current library code, so they are not an option.

The issue here is that the large number of defined column require very large integer values, each one to represent unique column. Some of these values will overflow the maximum value of integer type in 32-bit applications. As for the sums (where more than one column is required) these values will go much further the integer max value on 32-bit applications. Currently this is a serious problem if you are running an application using this library on 32-bit builds of PHP.

A major fix is required to allow 32-bit PHP to run this part of the API. This, however, requires more resources in implementation of simulated `unsigned long` type and the necessary operations with it. While the current implementation does not cover the whole API reference and this modification will consume probably same time as to cover all other API sections, since it is more likely engine architecture problem, it is considered as an extra additional feature, which is bound mainly with URL Metrics and should not affect the other end-points, where bit fields contain acceptable number of values, which certainly will fit in the size 32-bit integer.

The wrapping of the column bit field values for Mozscape URL Metrics API are defined in `UrlMetrics` class as follows:

```php
const Title                                     = 1;
const CanonicalUrl                              = 4;
const Subdomain                                 = 8;
const RootDomain                                = 16;
const ExternalEquityLinks                       = 32;
const SubdomainExternalLinks                    = 64;
const RootDomainExternalLinks                   = 128;
const EquityLinks                               = 256;
const SubdomainLinking                          = 512;
const RootDomainsLinking                        = 1024;
const Links                                     = 2048;
const SubdomainSubdomainLinking                 = 4096;
const RootDomainRootDomainLinking               = 8192;
const MozRankUrl                                = 16384;
const MozRankSubdomain                          = 32768;
const MozRankRootDomain                         = 65536;
const MozTrust                                  = 131072;
const MozTrustSubdomain                         = 262144;
const MozTrustRootDomain                        = 524288;
const MozRankExternalEquity                     = 1048576;
const MozRankSubdomainExternalEquity            = 2097152;
const MozRankRootDomainExternalEquity           = 4194304;
const MozRankSubdomainCombined                  = 8388608;
const MozRankRootDomainCombined                 = 16777216;
const SubdomainSpamScore                        = 67108864;
const Social                                    = 134217728;
const HTTPStatusCode                            = 536870912;
const LinksToSubdomain                          = 4294967296;
const LinksToRootDomain                         = 8589934592;
const RootDomainsLinkingToSubdomain             = 17179869184;
const PageAuthority                             = 34359738368;
const DomainAuthority                           = 68719476736;
const ExternalLinks                             = 549755813888;
const ExternalLinksToSubdomain                  = 140737488355328;
const ExternalLinksToRootDomain                 = 2251799813685248;
const LinkingCBlocks                            = 36028797018963968;
const TimeLastCrawled                           = 144115188075855872;
```
You can refer them simply as any other class constant, for exmaple `UrlMetrics::DomainAuthority`. To request more than one column from Mozscape service you have to use `|` logical bitwise operation in the `urlMetrics` method call of `DomainAuthority` class. An example how to do so is written below:

```php
$data = App::make('DomainAuthority')
    ->urlMetrics(
        'www.seomoz.org',
        UrlMetrics::DomainAuthority | UrlMetrics::PageAuthority
    );
```

**Important**: Keep in mind that any sum of these columns above the size of (signed) integer in 32-bit systems will result in unexpected behavior.

## Response Wrapping
The result of Mozscape URL Metrics service is JSON object, which is being decoded by this library in `stdClass` and is being passed to a new instance of `UrlMetrics` class. This is done in order to allow easy and unified access to the results, since all the results for the given columns above have a string key in the response, built of letters and symbols, for example `$response->pda` will be filled with *DomainAuthority*. To skip the part where you need to remember them all - an instantiated `UrlMetrics` is returned where calling a property with the same name as constants above will return the response value by the mapped key. This is done internally in the library through the use of `__get` PHP magic method.

```php
// Example consumption related to the request above
echo $data->DomainAuthority;
echo $data->PageAuthority;
```