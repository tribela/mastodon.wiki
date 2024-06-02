```ruby
Account.find_each do |acc|
  next if acc.avatar.url == acc.avatar_static_url
  acc.avatar.reprocess!(:static)
rescue
  nil
end

# Only process for local media attachments
# If you set remote media cache, remote media will automatically be processed later
MediaAttachment.local.reorder(id: :desc).find_each do |ma|
  ma.file.reprocess!(:thumbnail)
rescue
  nil
end
```