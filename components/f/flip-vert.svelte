<script>
import Icon from '@iconify/css-svelte';
import '../../css/k/k7--pf28c.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="k7--pf28c"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:flip-vert" {...props}></Icon>
