<script>
import Icon from '@iconify/css-svelte';
import '../../css/q/qij2x2b7x.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="qij2x2b7x"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:shape-short-rectangle-tall" {...props}></Icon>
