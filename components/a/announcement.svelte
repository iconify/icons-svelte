<script>
import Icon from '@iconify/css-svelte';
import '../../css/w/w9g1x3btm.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="w9g1x3btm"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:announcement" {...props}></Icon>
