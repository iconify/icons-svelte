<script>
import Icon from '@iconify/css-svelte';
import '../../css/l/lcqdhlbhd.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="lcqdhlbhd"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:influxdb-logo" {...props}></Icon>
