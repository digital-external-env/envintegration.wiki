This module contains methods for obtaining information about the user's activity with [Google Fit](https://developers.google.com/fit/rest/v1/get-started?hl=en):
- fitness bracelets
- smart watches
- sports applications

The methods allow you to get information about user activity through the Google FIT API. Data such as height and weight,
number of steps, sleep and sleep phases, time intervals of activity.

You must create an instance of the GoogleFitApi class by specifying in the client_token attribute a token received by
instructions

```python
class GoogleFitApi:
    async def get_sleeps_and_phases_by_time(
            self, start_data_time: int, end_data_time: int
    ) -> list[dict[str, Any]]:
        """
        Get data about the user's sleep and sleep phase.
        Args:
            start_data_time (int): Sleep start time to search
            start_data_time (int): Sleep end time to search
        Returns:
            list: dict of data about the user's sleep and sleep phase.
        """
        ...

    async def get_steps_from_walks(
            self, duration: int = GoogleFit.google_types.duration_type["7days"]
    ) -> int:
        """
        Get number of steps for all walks
        Args:
            duration (int): Walking range
        Returns:
            int:Number of steps for all walks
        """
        ...

    async def get_heights(self) -> list[dict[str, Any]]:
        """
        Get a list of the user's height
        Args:
            None
        Returns:
            list: dict of user's height in different records
        """
        ...

    async def get_weights(self) -> list[dict[str, Any]]:
        """
        Get a list of the user's weight
        Args:
            None
        Returns:
            list: dict of user's weight in different records
        """
        ...
```
[in progress]