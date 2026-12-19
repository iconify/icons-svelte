<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/i9y390bvj.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="i9y390bvj"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:medal-first" {...props}></Icon>
