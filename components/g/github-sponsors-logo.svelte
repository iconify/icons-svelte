<script>
import Icon from '@iconify/css-svelte';
import '../../css/y/y5y3xsbll.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="y5y3xsbll"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:github-sponsors-logo" {...props}></Icon>
