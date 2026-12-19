<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dp0ex6bcy.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="dp0ex6bcy"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:component-outline" {...props}></Icon>
