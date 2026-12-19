<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/x3c3r39hh.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="x3c3r39hh"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:camera-2" {...props}></Icon>
