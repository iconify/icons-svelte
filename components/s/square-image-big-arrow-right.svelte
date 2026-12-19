<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hg5hz5ikb.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="hg5hz5ikb"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:square-image-big-arrow-right" {...props}></Icon>
