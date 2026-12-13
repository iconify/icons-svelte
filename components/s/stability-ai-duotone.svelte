<script>
import Icon from '@iconify/css-svelte';
import '../../css/w/wqmd88bzf.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="primary wqmd88bzf"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="iconaut:stability-ai-duotone" {...props}></Icon>
