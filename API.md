# API

## `runTask`

**TL;DR - Call `runTask(obj, fn, timeout)` on any object to schedule work.**

Use `runTask` where you might use `setTimeout`, `setInterval`, or
`Ember.run.later`.

`runTask` will handle three common issues with the above APIs.

First, _`setTimeout` and `setInterval` do not use the runloop_. Ember uses
a [work queuing mechanism called the runloop ](https://guides.emberjs.com/v2.5.0/applications/run-loop/).
In order for the queues to flush without autoruns (a feature that helps devs
be lazy in development but is disabled in tests and harms performance), a
runloop must be added around a callstack. For example:

```js
import Component from '@glimmer/component';
import { tracked } from '@glimmer/tracking';
import { run } from '@ember/runloop';

export default class Example extends Component {
  @tracked date;

  constructor() {
    super(...arguments);

    window.setTimeout(() => {
      run(() => {
        this.date = new Date();
      });
    }, 500);
  },
});
```

There are [several ways to add runloops in the Ember API docs](http://emberjs.com/api/classes/Ember.run.html),
but regardless it is less than ideal to need to remember and reason about this.
Often `Ember.run.later` is used instead of `setTimeout`, for this reason. However
that still has issues.

Second, _none of `setTimeout`, `setInterval` or `Ember.run.later` bind the
timeout to the lifecycle of the context object_. If the example above is
re-written to use `Ember.run.later`...

```js
import Component from '@glimmer/component';
import { tracked } from '@glimmer/tracking';
import { run } from '@ember/runloop';

export default class Example extends Component {
  @tracked date;

  constructor() {
    super(...arguments);

    run.later(() => {
      this.date = new Date();
    }, 500);
  }
}
```

**We're still making a dangerous assumption that this component instance
still exists 500ms from now**. In practice, especially with tests, objects
scheduling timers may be destroyed by the time the timer fires. This causes
a number of unexpected errors. To fix this, the codebase is littered
with checks for `isDestroyed` state on objects retained after destruction:

```js
import Component from '@glimmer/component';
import { tracked } from '@glimmer/tracking';
import { run } from '@ember/runloop';

export default class Example extends Component {
  @tracked date;

  constructor() {
    super(...arguments);

    run.later(() => {
      // First, check if this object is even valid
      if (this.isDestroyed) {
        return;
      }
      this.date = new Date();
    }, 500);
  }
}
```

The code above is correct, but again, less than simple to write.
Instead, always use `runTask`. `runTask` entangles a timer with the
lifecycle of the object scheduling the work. When the object is destroyed,
the task is also cancelled.

Using `runTask`, the above can be written as:

```js
import Component from '@glimmer/component';
import { tracked } from '@glimmer/tracking';
import { runTask } from 'ember-lifeline';

export default class Example extends Component {
  @tracked date;

  constructor() {
    super(...arguments);

    runTask(
      this,
      () => {
        this.set('date', new Date());
      },
      500
    );
  }
}
```

## `cancelTask`

**TL;DR - Call `cancelTask(obj, cancelId)` to cancel either a `runTask`, `scheduleTask`, or `throttleTask` invocation.**

The `cancelTask` function allows you to cancel an active `runTask`, `scheduleTask`, or `throttleTask` invocation. The `cancelId` is the value returned by the `runTask`, `scheduleTask`, or `throttleTask` invocation.

```js
import Component from 'ember-component';
import { runTask, cancelTask } from 'ember-lifeline';

export default Component.extend({
  start() {
     this._cancelId = runTask(this, () => {
       console.log('This runs after 5 seconds if this component is still displayed');
     }, 5000)
  },

  disable() {
    cancelTask(this, this._cancelId);
  },
 });
 ```

## `pollTask`

**TL;DR - Call `pollTask(obj, fn [, token])` on any object to setup polling.**

Use `pollTask` where you might reach for recursive `runTask(obj, fn, ms)`, `Ember.run.later`, `setTimeout`, and/or `setInterval`.

When using recursive `runTask` or `run.later` invocations causes tests to pause forever. This is due to the fact
that the Ember testing helpers automatically wait for all scheduled tasks in the run loop to finish before
resuming execution in the normal test context.

And as a reminder, _`setInterval` should never be used_. Say you `setInterval(fn, 20);`.
Regardless of how long `fn` takes, a new call will be scheduled every
20ms. For example if `fn` took 80ms to run (not uncommon), then _four_
new `fn` calls would be in the browser's event queue waiting to fire
immediately. This causes memory issues (the queue may never flush)
and performance problems. Instead, you should be scheduling new work
_after_ the previous work was done. For example:

```js
import Component from '@glimmer/component';
import { tracked } from '@glimmer/tracking';
import { runTask } from 'ember-lifeline';

export default class Example extends Component {
  constructor() {
    super(...arguments);

    this.updateTime();
  }

  updateTime() {
    this.date = new Date();

    runTask(this, () => this.updateTime(), 20);
  }
}
```

In this way the true delay between setting `date` is `20ms + time the rendering took`.

However, more work is still needed since when used in an acceptance test, the
snippet above will cause the test to never complete.

To avoid this testing "freezing" behavior, we would need to update the component
to have different behavior when testing than when running in normal development /
production. Typically, this is done something like:

```js
import Ember from 'ember';
import Component from '@glimmer/component';
import { tracked } from '@glimmer/tracking';
import { runTask } from 'ember-lifeline';

export default class Example extends Componentd ({
  constructor() {
    super(...arguments);

    this.updateTime();
  }

  updateTime() {
    this.date = new Date();

    if (!Ember.testing) {
      runTask(this, () => this.updateTime(), 20);
    }
  }
}
```

Unfortunately, this makes it very difficult to actually test that the
polling is happening, and often times the polling behavior is itself
either fundamental to the objects purpose or difficult enough to warrant
its own tests.

This is where `pollTask` really shines. You could rewrite the above example to use `pollTask`
like this:

```js
import Component from '@glimmer/component';
import { tracked } from '@glimmer/tracking';
import { service } from '@ember/service';
import { runTask, pollTask } from 'ember-lifeline';

export const POLL_TOKEN = 'zee token';

export default class Example extends Component {
  @service time;

  @tracked date;

  constructor() {
    super(...arguments);

    pollTask(this, 'updateTime', POLL_TOKEN);
  }

  updateTime(next) {
    this.date = this.time.now();

    runTask(this, next, 20);
  }
}
```

In development and production, the `updateTime` method is executed initially during the components
`init` and then recursively called every 20ms after its processing finishes. When the component is
destroyed (e.g. no longer rendered on screen) any pending timers from `runTask` or `debounceTask`
calls are properly canceled (as usual with those methods).

If you want to stop polling at any time, you will need to call `cancelPoll`
instead of `runTask(this, next, delay)` - `cancelPoll` cleans up internal data
associated with the poll, avoiding a memory leak. You can also call `cancelPoll`
from outside the poll loop.

**NOTE**: Calls to `cancelPoll` do not cancel any nested `runTask` calls. You're required to cancel any
cancelable behaviors, including any calls to `runTask` using `cancelTask`.

In testing, the `updateTime` method would execute initially during the components instantiation (just like
in development and production environments), but would not automatically start polling. This allows
tests that are not related to the polling behavior to continue uninterrupted. To test the actual polling
functionality, import and use the provided `pollTaskFor` helper from `ember-lifeline/test-support`:

```js
import { module, test } from 'qunit';
import { setupRenderingTest } from 'ember-qunit';
import { render, settled } from '@ember/test-helpers';
import { pollTaskFor } from 'ember-lifeline/test-support';
import Service from '@ember/service';
import { POLL_TOKEN } from 'my-app/components/update-time';

let fakeNow;

module('updating-time', function(hooks) {
  setupRenderingTest(hooks);

  hooks.beforeEach(function() {
    this.owner.register(
      'service:time',
      class extends Service {
        now() {
          return fakeNow;
        }
      }
    );
  }),
    test('updating-time updates', async function(assert) {
      fakeNow = new Date(2016);

      await render(hbs`
      {{#updating-time as |time|}}
        {{time}}
      {{/updating-time}}
    `);

      assert.dom(this.element).hasText(fakeNow);

      fakeNow = new Date(2017);
      // you can optionally provide a user defined token
      await pollTaskFor(POLL_TOKEN);

      assert.dom(this.element).hasText(fakeNow);
    });
});
```

Note: If nothing has been queued for the given token, calling `pollTaskFor(token)` will trigger an error.

## `cancelPoll`

**TL;DR - Call `cancelPoll(obj, token)` to a `pollTask` invocation.**

The `cancelPoll` function allows you to cancel an active `pollTask` invocation.

```js
import Component from '@glimmer/component';
import { inject as service } from '@ember/service';
import { pollTask, runTask } from 'ember-lifeline';

export default AutoRefreshComponent extends Component {
  @service api;

  enableAutoRefresh() {
    this._pollToken = pollTask(this, (next) => {
      this.get('api').request('get', 'some/path')
        .then(() => {
          runTask(this, next, 1800);
        });
    });
  },

  disableAutoRefresh() {
    cancelPoll(this, this._pollToken);
  },
}
```

## `debounceTask`

**TL;DR - Call `debounceTask(obj, methodName, args*, wait, immediate)` on any object to debounce work.**

Debouncing is a common async pattern often used to manage user input. When a
task is debounced with a timeout of 100ms, it first schedules the work for
100ms later. Then if the same task is debounced again with (again) a timeout
of 100ms, the first timer is cancelled and a new one made for 100ms after
the second debounce request. If no request to debounce that task is made
for 100ms, the task executes.

Here is a good blog post about debounce and throttle patterns:
[jQuery throttle / debounce: Sometimes, less is more!](http://benalman.com/projects/jquery-throttle-debounce-plugin/)

Debouncing is a pattern for managing scheduled work over time, and so it
falls prey to some of the same faults as `setTimeout`. Again Ember provides
`Ember.run.debounce` to handle the runloop aspect, but does not provide
a simple solution for cancelling work when the object is destroyed.

Enter `debounceTask`. For example, no matter how quickly you click on this
component, it will only report the time if you have stopped clicking
for 500ms:

```js
import Component from '@glimmer/component';
import { tracked } from '@glimmer/tracking';
import { debounceTask } from 'ember-lifeline';

export default class Example extends Component {
  @tracked time;

  click() {
    debounceTask(this, 'reportTime', 500);
  }

  reportTime() {
    this.time = new Date();
  }
}
```

However if the component is destroyed, any pending debounce task will be
cancelled.

## `cancelDebounce`

**TL;DR - Call `cancelDebounce(obj, methodName)` to a `debounceTask` invocation.**

The `cancelDebounce` function allows you to cancel an active `debounceTask` invocation.

```js
import Component from '@glimmer/component';
import { debounceTask, cancelDebounce } from 'ember-lifeline';

export default LoggerComponent extends Component {
  logMe() {
    console.log('This will only run once every 300ms.');
  },

  click() {
    debounceTask(this, 'logMe', 300);
  },

  disable() {
    cancelDebounce(this, 'logMe');
  },
}
```

## `throttleTask`

**TL;DR - Call `throttleTask(obj, methodName, args*, spacing, immediate)` on any object to throttle work.**

When a task is throttled, it is executed immediately. For the length of the
timeout, additional throttle calls are ignored. Again, like debounce, throttle
falls prey to many issues shared by `setTimeout`, though fewer since the
work itself is always run immediately. Regardless even just for
consistency the API of `throttleTask` is presented:

```js
import Component from '@glimmer/component';
import { tracked } from '@glimmer/tracking';
import { throttleTask } from 'ember-lifeline';

export default class Example extends Component {
  @tracked time;

  click() {
    throttleTask(this, 'reportTime', 500);
  }

  reportTime() {
    this.time = new Date();
  }
}
```

In this example, the first click will update `time`, but clicks after that
for 500ms will be disregarded. Then, the next click will fire and start
a timeout window of its own.

Often it is desired to pass additional arguments to the throttle task. We
also need to reference the same function in order for throttling to work. In
order to achieve this it is recommended to make use of instance variables. This
enables the throttle function to use the arguments in the state they are in
at the time the task is executed:

```js
import Component from '@glimmer/component';
import { tracked } from '@glimmer/tracking';
import { throttleTask } from 'ember-lifeline';

export default class Example extends Component {
  @tracked lastClickedEl;
  _evt;

  click(evt) {
    this._evt = evt;
    throttleTask(this, 'updateClickedEl', 500);
  }

  updateClickedEl() {
    this.lastClickedEl = this._evt.target;
    this._evt = null;
  }
}
```

## `scheduleTask`

**TL;DR - Call `scheduleTask(obj, queueName, fnOrMethodName, args*)` on any object to schedule work on the run loop.**

Use `scheduleTask` where you might use `Ember.run.schedule`.

Like `runTask`, `scheduleTask` avoids common pitfalls of deferred work.

_`Ember.run.schedule` does not bind the scheduled work to the lifecycle of the context object_.

```js
import Component from '@glimmer/component';
import { tracked } from '@glimmer/tracking';
import { run } from '@ember/runloop';

export default class Example extends Component {
  @tracked date;

  constructor() {
    super(...arguments);

    run.schedule('actions', this, () => {
      this.date = new Date();
    });
  }
}
```

There's a chance that objects scheduling work may be destroyed by the time the
queue is flushed. Leaving behavior to chance invites flakiness. This manifests
as a number of unexpected errors. Fixing this issue requires checks for
`isDestroyed` state on objects retained after destruction:

```js
import Component from '@glimmer/component';
import { tracked } from '@glimmer/tracking';
import { run } from '@ember/runloop';

export default class Example extends Component {
  @tracked date;

  constructor() {
    super(...arguments);

    run.schedule('actions', this, () => {
      // First, check if this object is even valid
      if (this.isDestroyed) {
        return;
      }
      this.date = new Date();
    });
  }
}
```

The code above is correct, but less than ideal. Instead, always use
`scheduleTask`. `scheduleTask` entangles a scheduled task with the lifecycle of
the object scheduling the work. When the object is destroyed, the task is also
cancelled.

Using `scheduleTask`, the above can be written as:

```js
import Component from '@glimmer/component';
import { tracked } from '@glimmer/tracking';
import { scheduleTask } from 'ember-lifeline';

export default class Example extends Component {
  @tracked date;

  constructor() {
    super(...arguments);

    scheduleTask(this, 'actions', () => {
      this.date = new Date();
    });
  }
}
```

#### A word about the `afterRender` queue

Scheduling work on the `afterRender` queue has well known, negative performance implications.
Therefore, _`scheduleTask` is prohibited from scheduling work on the `afterRender` queue._
