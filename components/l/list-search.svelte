<script>
import Icon from '@iconify/css-svelte';
import '../../css/w/w1u9_174d.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="w1u9_174d"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:list-search" {...props}></Icon>
