# DDS
* Pull origin to make sure `k-exp` is up to date.
* Make a new branch.
* Go to `k-exp\kexp\config\dds_id.py`
* At the top, make sure the value of `N_uru` is accurate (the total number of urukul cards we are using). If not, increase it so that it is accurate.
* Add a new line under the lines that start with `self._aom_order`, of the format `self._aom_order[urukul_idx][ch_idx] = order`. Where `order` is `1` or `-1`.
* Add a new line under the lines containing `dds_assign`. Your new line should be of the format `self.{your_aom_name} = self.dds_assign(urukul_idx,ch_idx)`.
    * When choosing a new name, choose something descriptive.
* Save the file, commit your change, and open a pull request. Request review.

# TTL

# DAC