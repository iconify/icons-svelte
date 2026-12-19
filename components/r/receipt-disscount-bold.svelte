<script>
import Icon from '@iconify/css-svelte';
import '../../css/r/r1f_q2bgy.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="r1f_q2bgy"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:receipt-disscount-bold" {...props}></Icon>
