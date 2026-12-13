<script>
import Icon from '@iconify/css-svelte';
import '../../css/n/nje1pegzu.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="nje1pegzu"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="iconaut:flutter-solid" {...props}></Icon>
