```php

        // Now, create a instance of your class, define the behaviour
        // of the crawler (see class-reference for more options and details)
        // and start the crawling-process.
        $crawler = new MyCrawler();

        // Only get links from main html not comments or script code
        //$crawler->excludeLinkSearchDocumentSections( \PHPCrawlerLinkSearchDocumentSections::SCRIPT_SECTIONS | \PHPCrawlerLinkSearchDocumentSections::HTML_COMMENT_SECTIONS);

        $setUrlCacheType = 2; 		                    //Defines what type of cache will be internally used for caching URLs. (SQLite)
        $crawler->setLinkExtractionTags(["href"]);

        //Basic settings
        $crawler->setFollowMode(2);		                                    //Sets the basic follow-mode of the crawler.
        $crawler->setURL('https://www.php.net/'); 		                                                    //Sets the URL of the first page the crawler should crawl (root-page).
        $crawler->setUrlCacheType(PHPCrawlerUrlCacheTypes::URLCACHE_SQLITE); 		                                //Defines what type of cache will be internally used for caching URLs.

        // Filter-settings
        $crawler->addContentTypeReceiveRule("#text/html#"); 	                //Adds a rule to the list of rules that decides which pages or files - regarding their content-type - should be received
        $crawler->addURLFilterRule("/\bads\b|2o7|a1\.yimg|ad(brite|click|farm|revolver|server|tech|vert)|at(dmt|wola)|banner|bizrate|blogads|bluestreak|burstnet|casalemedia|coremetrics|(double|fast)click|falkag|(feedster|right)media|googlesyndication|hitbox|httpads|imiclk|intellitxt|js\.overture|kanoodle|kontera|mediaplex|nextag|pointroll|qksrv|speedera|statcounter|tribalfusion|webtrends/"); 		                            //Adds a rule to the list of rules that decide which URLs found on a page should be ignored by the crawler.
        #$crawler->addURLFilterRule($addURLFilterRule2); 		                            //Adds a rule to the list of rules that decide which URLs found on a page should be ignored by the crawler.
        $crawler->obeyNoFollowTags(false); 		                                //Decides whether the crawler should obey "nofollow"-tags
        $crawler->obeyRobotsTxt(false); 		                                    //Defines whether the crawler should parse and obey robots.txt-files.

        //Limit-settings
        $crawler->setRequestDelay(0.5); 		                                        //Sets a delay for every HTTP-requests the crawler executes.
        $crawler->setRequestLimit(1000); 		                                    //Sets a limit to the total number of requests the crawler should execute.

        // Linkfinding settings
        $crawler->enableAggressiveLinkSearch(false); 	                            //Enables or disables aggressive link-searching.

        //Other settings
        $crawler->setUserAgentString("Mozilla/5.0 (Windows NT x.y; rv:10.0) Gecko/20100101 Firefox/10.0");    //Sets the "User-Agent" identification-string that will be send with HTTP-requests.

        /*** Either not used or defaults suffice ***/
        // $crawler->setCrawlingDepthLimit($setCrawlingDepthLimit); 		                //Sets the maximum crawling depth
        //$crawler->setHTTPProtocolVersion($setHTTPProtocolVersion); 		                //Sets the HTTP protocol version the crawler should use for requests
        //$crawler->setPort($setPort);		                                                //Sets the port to connect to for crawling the starting-url set in setUrl().
        $crawler->setWorkingDirectory(PATH_DATA); 		                        //Sets the working-directory the crawler should use for storing temporary data.
        //$crawler->addURLFollowRule($addURLFollowRule); 		                            //Adds a rule to the list of rules that decide which URLs found on a page should be followd explicitly.
        //$crawler->setContentSizeLimit($setContentSizeLimit); 		                        //Sets the content-size-limit for content the crawler should receive from documents.
        //$crawler->setTrafficLimit($setTrafficLimit); 		                                //Sets a limit to the number of bytes the crawler should receive alltogether during crawling-process.
        //$crawler->addLinkSearchContentType($addLinkSearchContentType); 	                //Adds a rule to the list of rules that decide in what kind of documents the crawler should search for links in (regarding their content-type)
        //$crawler->excludeLinkSearchDocumentSections($excludeLinkSearchDocumentSections); 	//Defines the sections of HTML-documents that will get ignroed by the link-finding algorithm.
        //$crawler->setLinkExtractionTags($setLinkExtractionTags); 		                    //Sets the list of html-tags the crawler should search for links in.
        //$crawler->addLinkPriority($addLinkPriorityRegex, $addLinkPriority); 		        //Adds a regular expression togehter with a priority-level to the list of rules that decide what links should be prefered.
        //$crawler->addStreamToFileContentType($addStreamToFileContentType); 		        //Adds a rule to the list of rules that decides what types of content should be streamed diretly to a temporary file.
        //$crawler->enableCookieHandling($enableCookieHandling); 		                    //Enables or disables cookie-handling.
        //$crawler->requestGzipContent($requestGzipContent); 		                        //Enables support/requests for gzip-encoded content.
        //$crawler->setConnectionTimeout($setConnectionTimeout); 		                    //Sets the timeout in seconds for connection tries to hosting webservers.
        //$crawler->setFollowRedirects($setFollowRedirects); 		                        //Defines whether the crawler should follow redirects sent with headers by a webserver or not.
        //$crawler->setFollowRedirectsTillContent($setFollowRedirectsTillContent); 		    //Defines whether the crawler should follow HTTP-redirects until first content was found, regardless of defined filter-rules and follow-modes.
        //$crawler->setStreamTimeout($setStreamTimeout); 		                            //Sets the timeout in seconds for waiting for data on an established server-connection.

        /*** Potentially never used ***/
        //$crawler->addPostData($addPostData); 		                                        //Adds post-data together with an URL-rule to the list of post-data to send with requests.
        //$crawler->addBasicAuthentication($addBasicAuthentication); 		                //Adds a basic-authentication (username and password) to the list of basic authentications that will be send with requests.

        // Either split public proxy into IP/Port or fetch Torguard proxy from DB
        //$crawler->setProxy($setProxy); 		                                            //Assigns a proxy-server the crawler should use for all HTTP-Requests.

        //Process resumption
        //$crawler->enableResumption(); 		                                            //Prepares the crawler for process-resumption.
        //$crawler->getCrawlerId(); 		                                                //Returns the unique ID of the instance of the crawler
        //$crawler->resume(); 		                                                        //Resumes the crawling-process with the given crawler-ID
        $output->writeln(date("F j, Y, g:i a e ") . " Configured crawler!");

        $output->writeln(date("F j, Y, g:i a e ") . " Starting Crawler...");

        // Start crawling using multi processes
        #$crawler->goMultiProcessed(3);
        $crawler->go();

        // At the end, after the process is finished, we print a short
        $report = $crawler->getProcessReport();

        $output->writeln(date("F j, Y, g:i a e ") . " ============== Report ==============");
        $output->writeln(date("F j, Y, g:i a e ") . " Reason for the abortion of the crawling-process: " . $report->abort_reason);
        $output->writeln(date("F j, Y, g:i a e ") . " The total number of bytes the crawler received alltogether: " . $report->bytes_received);
        $output->writeln(date("F j, Y, g:i a e ") . " Will be TRUE if the page/file-limit was reached: " . var_export($report->file_limit_reached, TRUE));
        $output->writeln(date("F j, Y, g:i a e ") . " The total number of documents the crawler received: " . $report->files_received);
        $output->writeln(date("F j, Y, g:i a e ") . " The total number of links/URLs the crawler found and followed: " . $report->links_followed);
        $output->writeln(date("F j, Y, g:i a e ") . " The peak memory-usage the crawling-process caused: " . $report->memory_peak_usage);
        $output->writeln(date("F j, Y, g:i a e ") . " Will be TRUE if the crawling-process stopped becaus the traffic-limit was reached: " . var_export($report->traffic_limit_reached, TRUE));
        $output->writeln(date("F j, Y, g:i a e ") . " Will be TRUE if the crawling-process stopped because the overridable function handleDocumentInfo() returned a negative value: " . var_export($report->user_abort, TRUE));
        $output->writeln(date("F j, Y, g:i a e ") . " ============== Benchmarks ==============");
        $output->writeln(date("F j, Y, g:i a e ") . " The average data-transfer-rate per process: " . $report->avg_proc_data_transfer_rate);
        $output->writeln(date("F j, Y, g:i a e ") . " The average server connect-time: " . $report->avg_server_connect_time);
        $output->writeln(date("F j, Y, g:i a e ") . " The average server response time: " . $report->avg_server_response_time);
        $output->writeln(date("F j, Y, g:i a e ") . " The total data-throughput of the crawler: " . $report->data_throughput);
        $output->writeln(date("F j, Y, g:i a e ") . " The total time the crawling-process was running in seconds: " . $report->process_runtime);

```