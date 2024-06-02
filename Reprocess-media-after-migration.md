```ruby
Account.find_each do |acc|
  next if acc.avatar.url == acc.avatar_static_url
  next if acc.avatar.exists?(:static)
  acc.avatar.reprocess!(:static)
rescue
  nil
end

# Only process for local media attachments
# If you set remote media cache, remote media will automatically be processed later
MediaAttachment.local.reorder(id: :desc).find_each do |ma|
  next if ma.file.exists?(:small)
  ma.file.reprocess!(:small)
rescue
  nil
end
```