<script>
import Icon from '@iconify/css-svelte';
import '../../css/u/u6pu2420d.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="u6pu2420d"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:repeat-square" {...props}></Icon>
