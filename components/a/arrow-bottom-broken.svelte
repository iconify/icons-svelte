<script>
import Icon from '@iconify/css-svelte';
import '../../css/v/vte-zdhbr.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="vte-zdhbr"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:arrow-bottom-broken" {...props}></Icon>
