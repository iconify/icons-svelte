<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cdxf_p5wx.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="cdxf_p5wx"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:2-circles-diagonal-2" {...props}></Icon>
