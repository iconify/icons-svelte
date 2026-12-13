<script>
import Icon from '@iconify/css-svelte';
import '../../css/e/e018ltxqd.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="e018ltxqd"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="iconaut:windows-solid" {...props}></Icon>
