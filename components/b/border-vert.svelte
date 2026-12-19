<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cxoyq10cl.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="cxoyq10cl"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:border-vert" {...props}></Icon>
