<script>
import Icon from '@iconify/css-svelte';
import '../../css/n/neyp6pkzd.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="neyp6pkzd"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:arrow-bottom-twotone" {...props}></Icon>
