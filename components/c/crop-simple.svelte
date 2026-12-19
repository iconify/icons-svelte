<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cksxle4sc.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="cksxle4sc"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:crop-simple" {...props}></Icon>
