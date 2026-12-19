<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/c18_b2jip.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="c18_b2jip"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:square-pulse" {...props}></Icon>
