<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/i1n67tb5s.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="i1n67tb5s"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:gradient-descent" {...props}></Icon>
