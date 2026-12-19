<script>
import Icon from '@iconify/css-svelte';
import '../../css/w/wmjkqhwxi.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="wmjkqhwxi"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:clock-time-bold" {...props}></Icon>
