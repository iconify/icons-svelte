<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/jan10ccei.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="jan10ccei"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kubai-line:diamond" {...props}></Icon>
