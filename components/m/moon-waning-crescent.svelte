<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/fl__8abxz.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="fl__8abxz"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:moon-waning-crescent" {...props}></Icon>
