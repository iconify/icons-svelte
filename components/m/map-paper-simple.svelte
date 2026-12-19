<script>
import Icon from '@iconify/css-svelte';
import '../../css/y/y0n4l0b8f.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="y0n4l0b8f"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:map-paper-simple" {...props}></Icon>
