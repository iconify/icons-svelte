<script>
import Icon from '@iconify/css-svelte';
import '../../css/z/z2ssu1byh.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="z2ssu1byh"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:hexagon-circle-vert-line" {...props}></Icon>
