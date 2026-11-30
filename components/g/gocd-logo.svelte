<script>
import Icon from '@iconify/css-svelte';
import '../../css/w/wera18bbc.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="wera18bbc"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:gocd-logo" {...props}></Icon>
