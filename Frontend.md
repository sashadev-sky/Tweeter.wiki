# Vanilla User Search

```js
/**
 * just practice with vanilla DOM manipulation. Did not include this file
 * anywhere in the code - I never make an instance of it in the entry file, twitter.js
 *   - `UsersSearch` constructor will be passed an HTMLElement `el`
 *   - `querySelector` returns the first match
 */

import APIUtil from './api_util';
import FollowToggle from './follow_toggle';

class UsersSearch {
  constructor(el) {
    this.el = el;
    this.input = this.el.querySelector("input[name=username]");
    this.ul = this.el.querySelector(".users");

    this.input.addEventListener("input", this.handleInput.bind(this));
  }

  handleInput(event) {
    if (this.input.value === "") {
      this.render([]);
      return;
    }

    APIUtil.searchUsers(this.input.value)
      .then(users => this.render(users));
  }

  render(users) {
    // setting the innerHTML to '' is equivalent to removing all the child elements
    this.ul.innerHTML = '';

    for (let i = 0; i < users.length; i++) {
      const user = users[i];

      const a = document.createElement('a');
      a.textContent = user.username;
      a.setAttribute("href", `/users/${user.id}`);

      const li = document.createElement("li");
      li.appendChild(a);

      if (current_user) {
        const followToggle = document.createElement("button");
        
        if (user.id !== current_user) {
          new FollowToggle(followToggle, {
            userId: user.id,
            followState: user.followed ? "followed" : "unfollowed"
          });
        } else {
          new FollowToggle(followToggle, {
            userId: user.id,
            followState: "this is you!"
          });
        }
      
        li.appendChild(followToggle);
      }

      this.ul.appendChild(li);
    }
  }
}

module.exports = UsersSearch;

```