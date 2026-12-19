<script>
import Icon from '@iconify/css-svelte';
import '../../css/z/z19dhdega.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="z19dhdega"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:arrow-fat-line-down" {...props}></Icon>
