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
MediaAttachment.local.find_each(order: :desc) do |ma|
  next if ma.file.exists?(:small)
  ma.file.reprocess!(:small)
rescue
  nil
end

# Reprocess site upload (thumbnail, mascot, app icon, ...)
SiteUpload.find_each do |upload|
  next unless upload.file?
  upload.file.reprocess!
rescue
  nil
end
```

You may need to run `tootctl media remove-orphans` to remove old, unused processed files after this