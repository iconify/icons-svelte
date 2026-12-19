<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/fxlsa4wmb.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="fxlsa4wmb"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:square-video-pencil-simple" {...props}></Icon>
