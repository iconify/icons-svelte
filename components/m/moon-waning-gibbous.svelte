<script>
import Icon from '@iconify/css-svelte';
import '../../css/z/zmkx95ijs.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="zmkx95ijs"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:moon-waning-gibbous" {...props}></Icon>
