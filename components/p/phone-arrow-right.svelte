<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/jdrqjeo3a.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="jdrqjeo3a"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:phone-arrow-right" {...props}></Icon>
