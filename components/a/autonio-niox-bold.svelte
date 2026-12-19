<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/fej0p0m9o.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="fej0p0m9o"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:autonio-niox-bold" {...props}></Icon>
