<script>
import Icon from '@iconify/css-svelte';
import '../../css/n/ni_-rbbzc.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ni_-rbbzc"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:diamond-close" {...props}></Icon>
