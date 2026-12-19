<script>
import Icon from '@iconify/css-svelte';
import '../../css/k/kp267-0ba.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="kp267-0ba"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:export-3-bold" {...props}></Icon>
