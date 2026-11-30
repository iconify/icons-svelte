<script>
import Icon from '@iconify/css-svelte';
import '../../css/r/r6j53c2pj.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="r6j53c2pj"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kubai-line:shirt" {...props}></Icon>
