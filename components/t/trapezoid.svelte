<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/jotf7x4ho.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="jotf7x4ho"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kubai-line:trapezoid" {...props}></Icon>
