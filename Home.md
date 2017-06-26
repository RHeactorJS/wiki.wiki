**RHeactorJS** is the name for the shared components for :lock:[netwoRHk](https://github.com/ResourcefulHumans/netwoRHk) and :lock:[caRHds](https://github.com/ResourcefulHumans/caRHds).

Sharing components enables applications to only contain their specific domain code, but keep the *plumbing* in external libraries.

A component can be a library, like [`value-objects`](https://github.com/RHeactorJS/value-objects), or the implementation of a business function, like [`image-service`](https://github.com/RHeactorJS/image-service).

## Overview

The picture explains simplified how the components are tied together:

[[/uploads/application.png]]

The frontend is an Angular 1 app, which is hosted statically on AWS S3 and built using generic components from [`web-app`](https://github.com/RHeactorJS/web-app#readme). For deployment, [`build-views`](https://github.com/RHeactorJS/build-views#readme) is used to build a static version, which is uploaded to S3.

The server is a Node.js application running in AWS Beanstalk built using generic components from [`server`](https://github.com/RHeactorJS/server#readme). It follows ES/CQRS principles to some degree (currently the read model is not cached). Data is persisted using the [`event-store`](https://github.com/RHeactorJS/event-store#readme) in Redis.

The frontend and the server communicate via a RESTful, [JSON-LD](http://json-ld.org/) inspired API, by using shared models. These models offer the ability to ensure that every serialized JSON object can be deserialized to a proper, typed JavaScript object. For that [`value-objects`](https://github.com/RHeactorJS/value-objects#readme) are used to type simple values like email addresses, URIs, and [`models`](https://github.com/RHeactorJS/models#readme) to describe domain objects like users. Errors are described using [`errors`](https://github.com/RHeactorJS/errors#readme).

See [[DeepDive]] for a cross section of all involved components.

Read more about the design principles of the REST API [here](https://github.com/RHeactorJS/server/blob/002b3dbee76ac7a2c6abbce7b201389f489b49d0/README.md#restful-api).

### Server side

* [`server`](https://github.com/RHeactorJS/server#readme) 
[![npm version](https://img.shields.io/npm/v/@rheactorjs/server.svg)](https://www.npmjs.com/package/@rheactorjs/server)
[![Build Status](https://travis-ci.org/RHeactorJS/server.svg?branch=master)](https://travis-ci.org/RHeactorJS/server)
[![Test Coverage](https://codeclimate.com/github/RHeactorJS/server/badges/coverage.svg)](https://codeclimate.com/github/RHeactorJS/server/coverage)
[![Code Climate](https://codeclimate.com/github/RHeactorJS/server/badges/gpa.svg)](https://codeclimate.com/github/RHeactorJS/server)
* [`event-store`](https://github.com/RHeactorJS/event-store#readme)
[![npm version](https://img.shields.io/npm/v/@rheactorjs/event-store.svg)](https://www.npmjs.com/package/@rheactorjs/event-store)
[![Build Status](https://travis-ci.org/RHeactorJS/event-store.svg?branch=master)](https://travis-ci.org/RHeactorJS/event-store)
[![Test Coverage](https://codeclimate.com/github/RHeactorJS/event-store/badges/coverage.svg)](https://codeclimate.com/github/RHeactorJS/event-store/coverage)
[![Code Climate](https://codeclimate.com/github/RHeactorJS/event-store/badges/gpa.svg)](https://codeclimate.com/github/RHeactorJS/event-store)

### Frontend

* [`web-app`](https://github.com/RHeactorJS/web-app#readme)
[![npm version](https://img.shields.io/npm/v/@rheactorjs/web-app.svg)](https://www.npmjs.com/package/@rheactorjs/web-app)
[![Build Status](https://travis-ci.org/RHeactorJS/web-app.svg?branch=master)](https://travis-ci.org/RHeactorJS/web-app)
[![Test Coverage](https://codeclimate.com/github/RHeactorJS/web-app/badges/coverage.svg)](https://codeclimate.com/github/RHeactorJS/web-app/coverage)
[![Code Climate](https://codeclimate.com/github/RHeactorJS/web-app/badges/gpa.svg)](https://codeclimate.com/github/RHeactorJS/web-app)
* [`build-views`](https://github.com/RHeactorJS/build-views#readme)
[![npm version](https://img.shields.io/npm/v/@rheactorjs/build-views.svg)](https://www.npmjs.com/package/@rheactorjs/build-views)
[![Build Status](https://travis-ci.org/RHeactorJS/build-views.svg?branch=master)](https://travis-ci.org/RHeactorJS/build-views)
[![Code Climate](https://codeclimate.com/github/RHeactorJS/build-views/badges/gpa.svg)](https://codeclimate.com/github/RHeactorJS/build-views)

### Domain Models

* [`value-objects`](https://github.com/RHeactorJS/value-objects#readme)
[![npm version](https://img.shields.io/npm/v/@rheactorjs/value-objects.svg)](https://www.npmjs.com/package/@rheactorjs/value-objects)
[![Build Status](https://travis-ci.org/RHeactorJS/value-objects.svg?branch=master)](https://travis-ci.org/RHeactorJS/value-objects)
[![Test Coverage](https://codeclimate.com/github/RHeactorJS/value-objects/badges/coverage.svg)](https://codeclimate.com/github/RHeactorJS/value-objects/coverage)
[![Code Climate](https://codeclimate.com/github/RHeactorJS/value-objects/badges/gpa.svg)](https://codeclimate.com/github/RHeactorJS/value-objects)
* [`models`](https://github.com/RHeactorJS/models#readme)
[![npm version](https://img.shields.io/npm/v/@rheactorjs/models.svg)](https://www.npmjs.com/package/@rheactorjs/models)
[![Build Status](https://travis-ci.org/RHeactorJS/models.svg?branch=master)](https://travis-ci.org/RHeactorJS/models)
[![Test Coverage](https://codeclimate.com/github/RHeactorJS/models/badges/coverage.svg)](https://codeclimate.com/github/RHeactorJS/models/coverage)
[![Code Climate](https://codeclimate.com/github/RHeactorJS/models/badges/gpa.svg)](https://codeclimate.com/github/RHeactorJS/models)
* [`errors`](https://github.com/RHeactorJS/errors#readme)
[![npm version](https://img.shields.io/npm/v/@rheactorjs/errors.svg)](https://www.npmjs.com/package/@rheactorjs/errors)
[![Build Status](https://travis-ci.org/RHeactorJS/errors.svg?branch=master)](https://travis-ci.org/RHeactorJS/errors)
[![Test Coverage](https://codeclimate.com/github/RHeactorJS/errors/badges/coverage.svg)](https://codeclimate.com/github/RHeactorJS/errors/coverage)
[![Code Climate](https://codeclimate.com/github/RHeactorJS/errors/badges/gpa.svg)](https://codeclimate.com/github/RHeactorJS/errors)

### Testing

* [`yadda-feature-runner`](https://github.com/RHeactorJS/yadda-feature-runner#readme)
[![npm version](https://img.shields.io/npm/v/@rheactorjs/yadda-feature-runner.svg)](https://www.npmjs.com/package/@rheactorjs/yadda-feature-runner)
[![Build Status](https://travis-ci.org/RHeactorJS/yadda-feature-runner.svg?branch=master)](https://travis-ci.org/RHeactorJS/yadda-feature-runner)
[![Code Climate](https://codeclimate.com/github/RHeactorJS/yadda-feature-runner/badges/gpa.svg)](https://codeclimate.com/github/RHeactorJS/yadda-feature-runner)
* [`bdd-contexts`](https://github.com/RHeactorJS/bdd-contexts#readme)
[![npm version](https://img.shields.io/npm/v/@rheactorjs/bdd-contexts.svg)](https://www.npmjs.com/package/@rheactorjs/bdd-contexts)
[![Build Status](https://travis-ci.org/RHeactorJS/bdd-contexts.svg?branch=master)](https://travis-ci.org/RHeactorJS/bdd-contexts)
[![Code Climate](https://codeclimate.com/github/RHeactorJS/bdd-contexts/badges/gpa.svg)](https://codeclimate.com/github/RHeactorJS/bdd-contexts)

### Services

* [`aws-lambda`](https://github.com/RHeactorJS/aws-lambda#readme)
[![npm version](https://img.shields.io/npm/v/@rheactorjs/aws-lambda.svg)](https://www.npmjs.com/package/@rheactorjs/aws-lambda)
[![Build Status](https://travis-ci.org/RHeactorJS/aws-lambda.svg?branch=master)](https://travis-ci.org/RHeactorJS/aws-lambda)
[![Test Coverage](https://codeclimate.com/github/RHeactorJS/aws-lambda/badges/coverage.svg)](https://codeclimate.com/github/RHeactorJS/aws-lambda/coverage)
[![Code Climate](https://codeclimate.com/github/RHeactorJS/aws-lambda/badges/gpa.svg)](https://codeclimate.com/github/RHeactorJS/aws-lambda)
* [`image-service`](https://github.com/RHeactorJS/image-service#readme)
[![npm version](https://img.shields.io/npm/v/@rheactorjs/image-service.svg)](https://www.npmjs.com/package/@rheactorjs/image-service)
[![Build Status](https://travis-ci.org/RHeactorJS/image-service.svg?branch=master)](https://travis-ci.org/RHeactorJS/image-service)
[![Test Coverage](https://codeclimate.com/github/RHeactorJS/image-service/badges/coverage.svg)](https://codeclimate.com/github/RHeactorJS/image-service/coverage)
[![Code Climate](https://codeclimate.com/github/RHeactorJS/image-service/badges/gpa.svg)](https://codeclimate.com/github/RHeactorJS/image-service)
* [`template-mailer-aws-lambda`](https://github.com/RHeactorJS/template-mailer-aws-lambda#readme)
[![npm version](https://img.shields.io/npm/v/@rheactorjs/template-mailer-aws-lambda.svg)](https://www.npmjs.com/package/@rheactorjs/template-mailer-aws-lambda)
[![Build Status](https://travis-ci.org/RHeactorJS/template-mailer-aws-lambda.svg?branch=master)](https://travis-ci.org/RHeactorJS/template-mailer-aws-lambda)
[![Code Climate](https://codeclimate.com/github/RHeactorJS/template-mailer-aws-lambda/badges/gpa.svg)](https://codeclimate.com/github/RHeactorJS/template-mailer-aws-lambda)
* [`template-mailer-client`](https://github.com/RHeactorJS/template-mailer-client#readme)
[![npm version](https://img.shields.io/npm/v/@rheactorjs/template-mailer-client.svg)](https://www.npmjs.com/package/@rheactorjs/template-mailer-client)
[![Build Status](https://travis-ci.org/RHeactorJS/template-mailer-client.svg?branch=master)](https://travis-ci.org/RHeactorJS/template-mailer-client)
[![Test Coverage](https://codeclimate.com/github/RHeactorJS/template-mailer-client/badges/coverage.svg)](https://codeclimate.com/github/RHeactorJS/template-mailer-client/coverage)
[![Code Climate](https://codeclimate.com/github/RHeactorJS/template-mailer-client/badges/gpa.svg)](https://codeclimate.com/github/RHeactorJS/template-mailer-client)

## System requirements

All RHeactorJS applications are developed using the fairly recent version of Node.js.  
Currently we work with Node.js 7.

For persistence you need [Redis](https://redis.io/). For local development it's assumed that redis is running with the default settings and no password.

We run them on AWS with ElasticBeanstalk, ElastiCache (Redis), Lambda, CloudFront and S3.

## License

All RHeactorJS components are published under the MIT license.
