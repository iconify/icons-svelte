<script>
import Icon from '@iconify/css-svelte';
import '../../css/l/l3ov25bdw.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="l3ov25bdw"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:4-circles-diamond-connect-2" {...props}></Icon>
