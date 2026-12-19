<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/id75_sbvt.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="id75_sbvt"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:arrow-right-2-broken" {...props}></Icon>
