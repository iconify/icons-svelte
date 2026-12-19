<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/xdeidgb0e.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="xdeidgb0e"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:brackets-check" {...props}></Icon>
