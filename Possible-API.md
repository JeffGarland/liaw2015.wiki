Maybe this is some way to construct our API

```C++
int main(int argc, char **argv)
{
  auto defaults = PropertyList{ { "time_to_run", "10" }, { "user_name", "Bob" } };

  using FILE_t = std::unique_ptr<FILE, std::function<int(FILE*)>>;
  FILE_t fromFile(fopen("myConfig.plist"), fclose);

  auto myProgramConfig = ProgramConfig::CreateProgramConfig().
                         CreateProgramConfig(defaults, CONFIG_SCHEMA).
                         CreateProgramConfig(fromFile, CONFIG_SCHEMA).
                         CreateProgramConfig(argc, argv, CMDLINE_SCHEMA);
}
```

My dream interface for schema creation:

```C++
int main(int argc, char **argv)
{
  // quick and dirty setup attribute addition
  auto my_schema = Schema().
                   add_attribute<bool>("debug");
  // detailed version. Method names stolen from Python optparse 
  my_schema.add_attribute(Attribute<int>("timeout").set_help("Specify timeout in seconds").set_metavar("SECONDS"));
  // hierarchy encoded in string names
  my_schema.add_attribute<string>("network/smtp_server");
  // let library add its attributes into a sub-hierarchy
  my_schema.add_below("some_lib", some_lib::get_schema());
  
}
```