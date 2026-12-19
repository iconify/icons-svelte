<script>
import Icon from '@iconify/css-svelte';
import '../../css/s/sc1yobbcs.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="sc1yobbcs"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:toggle-off-bold" {...props}></Icon>
