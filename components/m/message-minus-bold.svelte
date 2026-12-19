<script>
import Icon from '@iconify/css-svelte';
import '../../css/r/rlgfignob.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="rlgfignob"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:message-minus-bold" {...props}></Icon>
