# CLI
 Commands used in terminal are parsed by CLI along with arguments and different flags and perform the dedicated functions/routine.

## Key Component
- Command \- Predefined function/routine.
- Arguments \- Input to the command and which is compulsory to perform function/routine.
- Flags \- Other optional arguments changes the behaviour for the default routine.

## Why do we need an CLI
- Faster and Flexible
- Reducing repetition in work
- Ease for the advance user.

(might be other as well can ping me up to add more! :) )

# CLI Libraries
* Argpase
* Click (referred by mentor)
* Typer (found on medium)

## Comparing Libraries

### Argparse
- This is very fundamental built-in library for building CLI's.
- No dependency over other packages.
- A huge community support.

### Click
- Widely used libraries for building the CLI's.
- Mostly focused over the fundamental CLI applications.
- No internal supports to API's. Need to do externally. (might add some snippet at the end)
- Need manual type checking.
- Manually need to add the help and documentation.
- Lightweight and faster.

####  API integration boilercode

```
import click
import asyncio
import aiohttp

def async_command(f):
    def wrapper(*args, **kwargs):
        asyncio.run(f(*args, **kwargs))
    return wrapper

@click.command()
@click.argument('url')
@async_command
async def fetch(url):
    """Fetch data from an API using async with a custom decorator."""
    try:
        async with aiohttp.ClientSession() as session:
            async with session.get(url) as response:
                data = await response.text()
                click.echo(data)
    except Exception as e:
        click.echo(f"Error: {e}")

if __name__ == "__main__":
    fetch()
```



### Typer
- Mostly use for complex applications.
- Inbuilt API support, inspired by the FastAPI.
- Inbuilt type checking from the python.
- Heavier in comparison to other two.
- Automatically generates the help and documentation.
- Dependency over Pydantic.

**Community is growing but isn't big as much for the click.**

#### API boilercode

```
import typer
import aiohttp
import asyncio

app = typer.Typer()

@app.command()
def fetch(url: str):
    """Fetch data from an API using async with Typer."""
    try:
        asyncio.run(fetch_data(url))
    except Exception as e:
        typer.echo(f"Error: {e}")

async def fetch_data(url: str):
    try:
        async with aiohttp.ClientSession() as session:
            async with session.get(url) as response:
                data = await response.text()
                typer.echo(data)
    except Exception as e:
        typer.echo(f"Error: {e}")

if __name__ == "__main__":
    app()

```


---
**My opinion** : I feel like both the libraries have very similarities. One might be easy to write and read whereas other might be bit hectic. Click is indeed a good choice for building CLI applications, especially with its large communities documentation, and proven reliability. As it's less abstracted which gives us more control and is good for our use-case. There are many projects/resources and support even if we got into some challenges and can be solved.

**Just an small effort for the contribution**

**Note:** There's always the chance of an improvement do let me know if any :smile:




