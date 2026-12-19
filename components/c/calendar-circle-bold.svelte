<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/tt3s-ov5m.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="tt3s-ov5m"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:calendar-circle-bold" {...props}></Icon>
