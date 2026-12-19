<script>
import Icon from '@iconify/css-svelte';
import '../../css/q/qqxse7o2n.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="qqxse7o2n"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:diamonds-bold" {...props}></Icon>
