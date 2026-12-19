<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/te0hbo6wl.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="te0hbo6wl"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:forward-square-bold" {...props}></Icon>
