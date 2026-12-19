<script>
import Icon from '@iconify/css-svelte';
import '../../css/v/vax-b9b2k.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="vax-b9b2k"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:component-twotone" {...props}></Icon>
