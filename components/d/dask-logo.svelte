<script>
import Icon from '@iconify/css-svelte';
import '../../css/s/snd8lbbqt.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="snd8lbbqt"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:dask-logo" {...props}></Icon>
