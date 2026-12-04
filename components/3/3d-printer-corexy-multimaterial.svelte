<script>
import Icon from '@iconify/css-svelte';
import '../../css/w/wmvowybyr.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="wmvowybyr"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="cbi:3d-printer-corexy-multimaterial" {...props}></Icon>
