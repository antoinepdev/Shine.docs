```ts
import { useEffect, useState } from "react"

type IData<T> = T | null
type IError = Error | null


interface IProps<T> {
  data: IData<T>
  loading: boolean
  error: IError
}

export function useFetch <T>(url: string): IProps<T>  {
  const [data, setData] = useState<IData<T>>(null)
  const [loading, setLoading] = useState(true)
  const [error, setError] = useState<IError>(null)

  useEffect(() => {
    async function fetchData() {
      try {
        const response = await fetch(url)
        if (!response.ok) throw new Error ('Fetching error')
        setData(await response.json())
      }
      catch (err) {
        setError(err as Error)
      }
      finally {
        setLoading(false)
      }
    }

    fetchData()
  }, [])
  return {data, loading, error}
}
```