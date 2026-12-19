<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/xwgn-0bnm.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="xwgn-0bnm"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:brackets-angle" {...props}></Icon>
