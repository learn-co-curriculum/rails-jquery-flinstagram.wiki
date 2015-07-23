# Liking and Un-liking with Ajax

## Overview

We start off with a fully functional Rails app, Flinstagram, that allows users to view, "like", and "unlike" Flatiron School pictures. Our job will be to "ajaxify" the creation and deletion of likes.


## Setup

1. `bundle`
2. `rake db:migrate && rake db:migrate RAILS_ENV=test`
3. `rake db:seed`
3. `rails s`
4. check out the app in the browser

As we can see, the app has a gallery of Flatiron School pictures and users can "like" and "unlike" them by clicking on the heart button. A customized message appears next to the heart depending on how many people have "liked" a picture and whether or not the current user has "liked" it.

The basic functionality is there, but the problem is that if a user likes or unlikes a picture, the entire page refreshes. This can get annoying, especially when you are liking or unliking a picture at the bottom of the page and then suddenly you're back at the top because of the refresh.

## Understanding the Codebase We Were Given

In order to build on the current functionality of this app, we'll need to understand a little better how the like button is working. Let's dig in!

Let's start by taking a look at the "like" button. Inspect it in the browser.

Most of the time, we send post requests over the internet via forms. But is this like button a form? In fact it is not. It is just a stylized `div` with a `span` with a glyphicon inside it, and that whole thing is wrapped in a link. Let's `subl .` and look at the code in the view.

Note that instead of being in `app/views/pictures/index.html.erb` where we might expect this view to live, it is just in `app/views/application/index.html.erb` since this is just a single page app.


In this view, we iterate over all the pictures and display a bunch of things for it, but the part we're concerned with is the `div` with the class of "like".

```html
<div class="like">
  <%= link_to like_path(id: picture.id), method: :post do %>
    <div class="like-btn text-center" picture_id="<%= picture.id %>">
      <span class="<%= picture.heart_class(current_user) %>"></span>
    </div>
  <% end %>
  <div class="likes-message">
    <%= picture.likes_message(current_user) %>
  </div>
</div>
```

Now we can see how the link is wrapped around a div and a span. The `link_to` helper can take a block! 

```html
<%= link_to some_path do %>
  <!-- awesome stuff goes here -->
<% end %>
```
We can also see that it's easy to make a post request using `link_to` just by passing it another argument, `method: :post`.

To figure out exactly where this link is going, let's go to the route file (`config/routes.rb`) to see what `like_path` is. It looks to be a custom route that was created like this:

```
post '/picture/:id/like' => 'pictures#like', as: :like
```
_Note: we should probably change this route to `'/pictures/:id/like'` to make it more RESTful_

Now we know where `like_path` is going - to the `like` action in the `PicturesController`. This is not one of our seven RESTful actions, but we can create custom actions as we see fit and this is an example of one.

And what is `id: picture.id` doing as an argument to `like_path`? This is how we pass things into `params` using a `link_to`.

Let's put a binding in the controller to confirm this:

```ruby
class PicturesController < ApplicationController

  def index
    @pictures = Picture.all
  end

  def like
    binding.pry
    @picture = Picture.find(params[:id])
    @picture.update_likes(current_user)
    redirect_to root_path
  end

end
```

```
[1] pry(#<PicturesController>)> params
=> {"_method"=>"post",
 "authenticity_token"=>
  "uWbxGqbni27R4F7j3jsc+flmDC4FdrKW6BzU971G0JBMHD9UXvACsKtsOxGbAzONQI+a4RoLh3ZCyhSTH8UvOA==",
 "controller"=>"pictures",
 "action"=>"like",
 "id"=>"1"}
```

Now we see that the `id` parameter, which we set to `picture.id` in the `link_to`, made it into our params hash. 

**As an aside, note that you can pass _any parameters you want_ to into a `link_to` helper if you want to be able to access it in the controller. for example, I can do this `link_to like_path(id: picture.id, cat: 'meow')`, and I'll now have a top level key of `cat` in my params hash poining to the value `'meow'`. This is a contrived example, but it's good to know we have the ability to do this.**

So back in the `pictures#like` action, the id that got passed into params is used to find the picture and then `@picture.update_likes(current_user)` gets called. Let's look at the `update_likes` method in the `Picture` model. In fact, let's look at the whole `Picture` model since it contains a lot of helper methods that are called in `#update_likes`:

```ruby
class Picture < ActiveRecord::Base
  belongs_to :user
  has_many :likes

  # send a `user` object into this method and if that user already liked the current `Picture` instance, make the user `unlike` it, otherwise make the user `like` it. This method kind of "toggles" a like.
  def update_likes(user)
    user_liked?(user) ? unlike(user) : like(user)
  end

  def likes_message(user)
    if ajax_fail || !user_liked?(user)
      "<strong>#{self.likes.count} people</strong> like this image".html_safe
    else
      "<strong>You</strong> and <strong>#{self.likes.count - 1} other people</strong> like this image".html_safe
    end
  end

  def heart_class(user)
    if user_liked?(user)
      "glyphicon glyphicon-heart red-heart"
    else
      "glyphicon glyphicon-heart grey-heart"
    end
  end

  private
      # see if any `likes` exist for this picture where the `user_id`  of the like matches the id of the user that was passed in.
      def user_liked?(user)
        self.likes.any? do |like| 
          like.user_id == user.id 
        end
      end

      # create a new `like` for the user passed in
      def like(user)
        self.likes.create(user_id: user.id)
      end

      # destroy the existing `like` for the user passed in
      def unlike(user)
        self.likes.find_by(user_id: user.id).destroy
      end

      # what is this for? maybe a red flag that something will go wrong with the ajax call? 
      def ajax_fail
        # fixes error that occurs when user_liked? is called with ajax
        self.likes.count != self.likes.length
      end

end
```

Ok, so now that we have a handle on what's going on when `update_likes` gets called and we basically get the flow of how the liking/unliking feature works, let's start "ajaxifying" it!

## Creating Likes with Ajax

### 1) Document Ready Function
We need to write some JavaScript to add Ajax functionality to this "like" button. Let's start with a document ready function in `app/assets/javascripts/picture.js`.

Shorthand jQuery document ready function:

```javascript
$(function(){

});
```

### 2) Event Listener
It seems reasonable to want to add an event listener to the "like" button, which has a class of 'like-btn':

```javascript
$(function(){
  $('.like-btn').click(function(){
    debugger;
  });
});
```
But if we look at what `this` is inside there, we don't see the link so there's no url to grab for our Ajax request.

**Discussion: How do we decide what to attach our event listeners to? Is there a way we could get this working with an event listener on the like button itself? Yes, we could traverse the DOM from that button to find the url we need. But since what we really need for our ajax call is the information stored in the link, it probably makes more sense to attach the listener to the link, or maybe its parent.**

That link lives inside a div with the class like.

```javascript
$(function(){
  $('.like a').click(function(){
    debugger;
  });
});
```

Now, when we hit the debugger in the console, what is `this`?

```
> this
> <a rel=​"nofollow" data-method=​"post" href=​"/​pictures/​1/​like">​…​</a>​
```

### 3) Grab Information for the Ajax Request

**Discussion: What do we need to find out from this link in order to make the Ajax request? We probably need a url and a method so we can hit the correct action in the controller. **

Let's stay in console and play around to find what we need:
```
> $(this).attr('href')
> "/pictures/1/like"
> $(this).data('method')
>"post"
```

Cool - looks good, so let's save these as variables in our JavaScript code:

```javascript
$(function(){
  $('.like a').click(function(){
    var url = $(this).attr('href');
    var method = $(this).data('method');
  });
});
```

### 4) Make the Ajax Request

```javascript
$(function(){
  $('.like a').click(function(){
    var url = $(this).attr('href');
    var method = $(this).data('method');

    $.ajax({
      url: url,
      method: method
    });
  });
});
```

Let's make sure this Ajax call is going where we think it should based on the url and the method - the `pictures#like` action.

Put a binding at the top of the controller action, then refresh the page, click the button, and watch the binding get hit!

### 5) Stopping Propagation and Preventing Default

If we exit the binding, what happens?

It seems to hit the binding again! What's going on?

This is our click event bubbling up the DOM. Let's `stopPropagation()`!

```javascript
$(function(){
  $('.like a').click(function(e){
    e.stopPropagation();
    
    var url = $(this).attr('href');
    var method = $(this).data('method');

    $.ajax({
      url: url,
      method: method
    });
  });
});
```

Now it's stopped the event from happening more than once, but we get another error in the browser:

```
Routing Error
No route matches [GET] "/pictures/1/like"
```

Why did this happen? Well, the default behavior of the link is to make a "GET" request to its url. We have to `preventDefault()` to fix this.

```javascript
$(function(){
  $('.like a').click(function(e){
    e.stopPropagation();
    e.preventDefault();
    
    var url = $(this).attr('href');
    var method = $(this).data('method');

    $.ajax({
      url: url,
      method: method
    });
  });
});
```

Ok, now we can see in our server logs that when we click the button the like gets created or destroyed as it should, and the page does not refresh, but we are not doing anything to update the DOM.

### 6) Handling the Response of the Ajax Call

So, we saw that our Ajax call hit the controller, and since we want to send some JavaScript back to manipulate the DOM when the like gets created or destroyed, we need to tell our controller to `respond_to` JavaScript!

```ruby
  def like
    @picture = Picture.find(params[:id])
    @picture.update_likes(current_user)

    respond_to do |format|
      format.html { redirect_to root_path }
      format.js { binding.pry }
    end
  end
```

**Question: Are we going to hit that binding?**

No. We don't. Why?

Because we did not tell our Ajax call we want to get JavaScript back. Let's do that:

```javascript
$.ajax({
  url: url,
  method: method,
  dataType: 'script'
});
```

Now we hit the binding.

**Question: Where will Rails go next? By default, it will try to render a particular view: `app/views/pictures/like.js`.**

If we exit the binding, we see Rails complaining about a missing template:

```
Completed 500 Internal Server Error in 80928ms

ActionView::MissingTemplate - Missing template pictures/like, application/like with {:locale=>[:en], :formats=>[:js, :html], :variants=>[], :handlers=>[:erb, :builder, :raw, :ruby, :coffee, :jbuilder]}.
```

So, let's make the template it's looking for.

Create a folder within the views directory, `pictures`. In that folder, create a file, `like.js.erb`. We can just use the `.js` file ending, but by adding `.erb`, we can use embedded ruby in that file as well. That will be very useful.

Throw a debugger in there and make sure that debugger gets hit the next time you click on a like button.

### 7) Updating the DOM

Let's put some jQuery code into `app/views/pictures/like.js.erb` to make the like button appear the way we want it to after the like gets created or destroyed.

What part of the view will we want to update? Only the part that is responsible for showing the like button for the picture that just got liked (or unliked).

#### Creating a partial

In `app/views/index.html.erb`, we can see that there is a div where all of this lives, with the class of like.

In order to be able to use just this part of the view in our `like.js.erb`, let's separate it into a partial: `app/views/pictures/_like.html.erb`:

```html
<div class="like">
  <%= link_to like_path(id: picture.id), method: :post do %>
    <div class="like-btn text-center" picture_id="<%= picture.id %>">
      <span class="<%= picture.heart_class(current_user) %>"></span>
    </div>
  <% end %>
  <div class="likes-message"><%= picture.likes_message(current_user) %></div>
</div> <!-- end like -->
```
And, in `app/views/index.html.erb`, where that div used to be:

```html
<%= render 'pictures/like', picture: picture %>
```

**Discussion: What is going on in the code above? What is `picture: picture` all about? (We're passing a local variable to our partial).***

Reload the page to make sure nothing is broken before going forward.

#### Adding a unique id to the like div

Now, we should probably add an id to the like div so we'll have a way of using jQuery to grab onto the right thing when we're updating it in `like.js.erb`. We need to know _exactly which button to update_.

It makes sense to give it an id that matches the picture id:

```html
<div class="like" id="<%= picture.id %>">
  ...
</div>
```

**Discussion: Why is this id important? Would we be able to select the right like div to update without it?**

#### Selecting and re-rendering the partial

Back in `create.js.erb`, let's write some code to select the div that we want to update. Use a debugger to prove that it's selecting the right thing.

```
var id = "<%= @picture.id %>";

$("#" + id)
```

**Discussion: How do we have access to `@picture` here?**

All we want is to render this div all over again. Essentially, we want to replace the div that is currently there with a new version of it since the "like" has been updated on that picture.

We can use the jQuery `replaceWith()` function for this. Read about it [here](http://api.jquery.com/replacewith/).

```
var id = "<%= @picture.id %>";

$("#" + id).replaceWith("<%= %>")
```

What happens when we click the button now? The first time we click it, it updates exactly as we want it to and there is no page refresh. But the second time, it refreshes the page! 

**Discussion: Why is this happening? The event listener is there and it works fine until the partial gets rendered again. This "new" div that we've replaced the old one with has no event listener!**

**What should we do to fix this?**

We need to put a listener on the parent, a div with the class bottom-content:

```javascript
$(function(){
  $('.bottom-content').on('click', '.like a', function(e){
    e.stopPropagation();
    e.preventDefault();

    var url = $(this).attr('href');
    var method = $(this).data('method');

    $.ajax({
      url: url,
      method: method,
      dataType: 'script'
    });
  });
});
```
OK, now things are sort of fixed, but it still isn't working the way we want. Specifically, the heart isn't changing color when it should be.

**Discussion: How can we begin to debug this? Where should we look? Let's look a little closer at the method that is responsible for changing the class of the heart to change its color.**

In the `Picture` model, we find this method:

```
def heart_class(user)
  if user_liked?(user)
    "glyphicon glyphicon-heart red-heart"
  else
    "glyphicon glyphicon-heart grey-heart"
  end
end
```
And this method calls another method:

```
  private

      def user_liked?(user)
        self.likes.any? do |like| 
          like.user_id == user.id 
        end
      end
```

Let's put a binding in there to see what may be going wrong:

```
def heart_class(user)
  if user_liked?(user)
    binding.pry
    "glyphicon glyphicon-heart red-heart"
  else
    binding.pry
    "glyphicon glyphicon-heart grey-heart"
  end
end
```

So, if we click on the button a few times we can see that we are not always hitting the correct binding. What is going on here? Clearly the `user_liked?` method is not working as it should.

### Accounting for Reloading 

The `ajax_fail` method gives us a hint of what is going on here. Notice that it is being called in the `likes_message` method but not in the `heart_class` method. This is probably why the likes message updates but the heart class does not.

But what is failing? Is it Ajax? No. It is the method that updates the heart color and likes message, which it does by calling `user_liked?`. So `user_liked?` is probably the culprit.

What's going on is `self.likes` does not accurately reflect the collection of likes on the second click of the button. This is because of caching!

Look [here](http://guides.rubyonrails.org/association_basics.html) and search for `force_reload` within that documentation to read about what's going on.

We can also investigate what the `ajax_fail` method is doing.

```ruby
def ajax_fail
  # fixes error that occurs when user_liked? is called with ajax
  binding.pry
  self.likes.count != self.likes.length 
end
```

If we hit this binding we can see that while `self.likes.count` causes a SQL query to fire and hit the database, `self.likes.length` does not. That's why they are sometimes different, if caching has occurred. 

The documentation here (http://guides.rubyonrails.org/association_basics.html) explains how to force an association to reload. It reloads by default with a page refresh but with Ajax the page does not refresh so the data is cached and does not reflect accurately what we really want to see.

#### Forcing Reload

```ruby
def user_liked?(user)
  self.likes(true).any? do |like| 
    like.user_id == user.id 
  end
end
```
Passing in `true` to any association forces a reload. Now we don't need our `ajax_fail` method at all.
Now everything works as we want!
