<script>
import Icon from '@iconify/css-svelte';
import '../../css/o/oo5c5ynkx.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="oo5c5ynkx"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:more-square-bold" {...props}></Icon>
