<script>
import Icon from '@iconify/css-svelte';
import '../../css/y/ym7p00uhx.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ym7p00uhx"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kubai-line:line-squiggle" {...props}></Icon>
