<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/h4ok7-bzb.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="h4ok7-bzb"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="reicon:gemini" {...props}></Icon>
