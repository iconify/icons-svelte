<script>
import Icon from '@iconify/css-svelte';
import '../../css/g/g49j3ibex.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="g49j3ibex"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:text-block-bold" {...props}></Icon>
