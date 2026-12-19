<script>
import Icon from '@iconify/css-svelte';
import '../../css/w/we0uz8dvb.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="we0uz8dvb"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:heart-circle-bold" {...props}></Icon>
