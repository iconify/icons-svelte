<script>
import Icon from '@iconify/css-svelte';
import '../../css/s/se0bgcbbu.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="se0bgcbbu"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:chainlink-link-broken" {...props}></Icon>
