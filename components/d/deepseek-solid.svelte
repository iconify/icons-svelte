<script>
import Icon from '@iconify/css-svelte';
import '../../css/s/sh9a68smr.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="sh9a68smr"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="iconaut:deepseek-solid" {...props}></Icon>
