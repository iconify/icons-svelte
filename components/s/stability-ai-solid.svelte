<script>
import Icon from '@iconify/css-svelte';
import '../../css/n/nsjam_blp.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="nsjam_blp"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="iconaut:stability-ai-solid" {...props}></Icon>
