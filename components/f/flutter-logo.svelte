<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/ccu6w1bme.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ccu6w1bme"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:flutter-logo" {...props}></Icon>
