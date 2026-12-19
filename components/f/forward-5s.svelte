<script>
import Icon from '@iconify/css-svelte';
import '../../css/w/wrf4bdcka.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="wrf4bdcka"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:forward-5s" {...props}></Icon>
