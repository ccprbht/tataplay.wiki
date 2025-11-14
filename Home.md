SalesforceInteractions.init({}).then(() => {
    let reloadFlag = false;
    // Poll the page to see if the URL has changed or reloadFlag === true, if so re-fi
    const handleSPAPageChange = () => {
        let url = window.location.pathname;
        const urlChangeInterval = setInterval(() => {
            if (url !== window.location.pathname || reloadFlag) {
                url = window.location.pathname;
                reloadFlag = false;
                //console.log(document.readyState);
                SalesforceInteractions.reinit();
                console.log("SPA - REINIT");
            }
        }, 500);
    };

    const eventNameBanner = () => {
        let eventName;
        if (/on-demand/.test(window.location.href)) {

            eventName = "ON-DEMAND-HOME-CLICK";

            console.log(eventName);
        } else if (/\/live-tv/.test(window.location.href)) {

            eventName = "LIVE-HOME-CLICK";
            console.log(eventName);
        } else {
            eventName = "HOME-CLICK";
            console.log(eventName);
        }
        return eventName;
    };


    const eventNameVideo = () => {
        let eventName;
        if (/catchup/.test(window.location.href)) {
            eventName = "PLAY-ONDEMAND";
            console.log(eventName);
        } else if (/\/live-tv/.test(window.location.href)) {
            eventName = "PLAY-LIVETV";
            console.log(eventName);
        } else {
            eventName = "PLAY-OTHER";
            console.log(eventName);
        }
        return eventName;
    };

    const sitemapConfig = {
        global: {

            listeners: [
                SalesforceInteractions.listener("click", ".menu li a", (e) => {
                    const evetNameHeader = SalesforceInteractions.cashDom(e.target).prev().text().trim().toUpperCase();
                    if (evetNameHeader == "HOME" || evetNameHeader == "LIVE TV" || evetNameHeader == "ON DEMAND" || evetNameHeader == "MY BOX") {
                        SalesforceInteractions.sendEvent({
                            interaction: {
                                name: "HOME-" + evetNameHeader
                            },
                        });
                    }
                }),
                SalesforceInteractions.listener("click", ".banner_outer", () => {
                    SalesforceInteractions.sendEvent({
                        interaction: {
                            name: eventNameBanner()
                        },
                    });
                }),
                SalesforceInteractions.listener("click", ".header-search-icon", () => {
                    SalesforceInteractions.sendEvent({
                        interaction: {
                            name: "SEARCH"
                        },
                    });
                    SalesforceInteractions.sendEvent({
                        interaction: {
                            name: "OPEN-SEARCH-CLICK"
                        },
                    });
                    SalesforceInteractions.sendEvent({
                        interaction: {
                            name: "SEARCH-START"
                        },
                    });
                }),
                SalesforceInteractions.listener("click", ".video_outer", () => {
                    SalesforceInteractions.sendEvent({
                        interaction: {
                            name: "PLAY-CONTENT"
                        },
                    });
                    SalesforceInteractions.sendEvent({
                        interaction: {
                            name: eventNameVideo()
                        },
                    });
                }),
            ],

        },
        pageTypes: [
            {
                name: "TATA-PLAY-IMPRESSION-HOME",
                isMatch: () => /www.tataplay.com\/$/.test(window.location.href) || /qa-portal.tataplay.com\/$/.test(window.location.href) ,
                interaction: {
                    name: "TATA-PLAY-IMPRESSION-HOME",
                },
                contentZones: [
                  { name: "home_hero", selector: ".home-top .graphic" },
                ],
                listeners: [
                    SalesforceInteractions.listener("click", ".sub-heading a", (e) => {
                            SalesforceInteractions.sendEvent({
                                interaction: {
                                    name: "HOME-" + SalesforceInteractions.cashDom(e.target).text()
                                },
                            });
                    }),
                ],
            },
            {
                name: "/tata-play-new-dth-connection-online/get-connection",
                isMatch: () => /tata-play-new-dth-connection-online\/get-connection/.test(window.location.href),
                interaction: {
                    name: "/tata-play-new-dth-connection-online/get-connection",
                },
            },
            {
                name: "/dth/set-top-box/tata-play-binge-plus",
                isMatch: () => /dth\/set-top-box\/tata-play-binge-plus/.test(window.location.href),
                interaction: {
                    name: "/dth/set-top-box/tata-play-binge-plus",
                },
            },
            {
                name: "/binge/tata-play-binge-prime",
                isMatch: () => /binge\/tata-play-binge-prime/.test(window.location.href),
                interaction: {
                    name: "/binge/tata-play-binge-prime",
                },
            },
            {
                name: "IMPRESSION-HOME",
                isMatch: () => /^\/$/.test(window.location.pathname),
                interaction: {
                    name: "IMPRESSION-HOME",
                },
                contentZones: [
                  { name: "watch_home_hero", selector: "#card_78144_3530888" }
                ],
            },
            {
                name: "IMPRESSION-LIVE-HOME",
                isMatch: () => /\/live-tv/.test(window.location.href),
                interaction: {
                    name: "IMPRESSION-LIVE-HOME",
                }
            },
            {
                name: "IMPRESSION-ON-DEMAND-HOME",
                isMatch: () => /\/on-demand/.test(window.location.href),
                interaction: {
                    name: "IMPRESSION-ON-DEMAND-HOME",
                }
            },
            {
                name: "SEARCH-LANDING",
                isMatch: () => /\/search-landing/.test(window.location.href),
                interaction: {
                    name: "SEARCH-LANDING",
                },
                listeners: [
                    SalesforceInteractions.listener("click", "#searchTxt", () => {
                        SalesforceInteractions.sendEvent({
                            interaction: {
                                name: "SEARCH-RESULT",
                            },
                        });
                    }),
                    SalesforceInteractions.listener("click", ".auto_search_outer ", () => {
                        SalesforceInteractions.sendEvent({
                            interaction: {
                                name: "SEARCH-RESULT-CLICK",
                            },
                        });
                    }),
                ],
            },
            {
                name: "SEARCH",
                isMatch: () => /\/search/.test(window.location.href),
                interaction: {
                    name: "SEARCH",
                }
            },
            {
                name: "other",
                isMatch: () => /\//.test(window.location.href),
                interaction: {
                    name: "other page",
                }
            }
        ]
    };
    handleSPAPageChange();
    SalesforceInteractions.initSitemap(sitemapConfig);
});