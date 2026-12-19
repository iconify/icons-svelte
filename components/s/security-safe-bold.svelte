<script>
import Icon from '@iconify/css-svelte';
import '../../css/r/rqoxrccqf.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="rqoxrccqf"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:security-safe-bold" {...props}></Icon>
