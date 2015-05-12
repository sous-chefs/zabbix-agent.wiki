Welcome to the zabbix-agent wiki!
# Chef Cookbook - zabbix-agent
[![CK Version](http://img.shields.io/cookbook/v/zabbix-agent.svg)](https://supermarket.getchef.com/cookbooks/zabbix-agent)
[![Build Status](https://secure.travis-ci.org/TD-4242/zabbix-agent.png)](http://travis-ci.org/TD-4242/zabbix-agent)
[![Gitter](https://badges.gitter.im/Join Chat.svg)](https://gitter.im/TD-4242/zabbix-agent?utm_source=badge&utm_medium=badge&utm_campaign=pr-badge&utm_content=badge)

This cookbook installs and configures the zabbix-agent with sane defaults and very minimal dependencies.

I use this cookbook mostly to test out cookbook development techniques such as lint/unit/integration testing.  travis-ci integration.  Attempting to be overly feature complete, and include multiple install types and configurations that may never be used.  I also try to make sure that it should "just work" out of the box with minimal assumptions.

As you can see the dependancy tree has changed significantly:

New zabbix-agent cookbook:
https://raw.githubusercontent.com/TD-4242/zabbix-agent/master/graph.png

Old zabbix cookbook:
https://raw.githubusercontent.com/TD-4242/zabbix-agent/master/zabbix.png