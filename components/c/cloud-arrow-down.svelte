<script>
import Icon from '@iconify/css-svelte';
import '../../css/u/uhv-vsbth.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="uhv-vsbth"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:cloud-arrow-down" {...props}></Icon>
