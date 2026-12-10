<script>
import Icon from '@iconify/css-svelte';
import '../../css/y/y2ujus60e.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":256,"height":256};
const content = `<path class="y2ujus60e"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pullo:drum-thin" {...props}></Icon>
