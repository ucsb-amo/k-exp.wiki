So you've plugged in a new device to the control system, and now you want to make it work with your experiment.

Before making changes to the code:
* Pull origin to make sure `k-exp` is up to date.
* Make a new branch.

# DDS
* Go to `k-exp\kexp\config\dds_id.py`
* At the top, make sure the value of `N_uru` is accurate (the total number of urukul cards we are using). If not, increase it so that it is accurate.
* Add a new line under the lines that start with `self._aom_order`, of the format `self._aom_order[urukul_idx][ch_idx] = order`. Where `order` is `1` or `-1`.
* Add a new line under the lines containing `dds_assign`. Your new line should be of the format `self.{your_aom_name} = self.dds_assign(urukul_idx,ch_idx)`.
    * When choosing a new name, choose something descriptive.

# TTL
* Go to `k-exp\kexp\base\devices.py`
* Add a new line of the format `self.ttl_{your_ttl_name} = self.get_device("ttlkey")`.
    * TTL keys are of the format "ttl{number}", where the number counts up from 0 (starting from the top-left TTL channel). The number counts up as you go down each TTL card from left to right.

# DAC Channel
* Go to `k-exp\kexp\base\devices.py`
* Add a new line of the format `self.dac_ch_{your_dac_ch_name} = {ch_number}`. That's it, since the zotino device already exists. You can now use this as an argument to `set_dac(ch,voltage)`.

# After making changes
* Save the files
* Commit your change, and open a pull request 
* Request review