<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/c628_acvm.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="c628_acvm"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:direct-left" {...props}></Icon>
