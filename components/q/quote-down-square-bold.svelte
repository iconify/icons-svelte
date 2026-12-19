<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/t03uxhbdw.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="t03uxhbdw"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:quote-down-square-bold" {...props}></Icon>
