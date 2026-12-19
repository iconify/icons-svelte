<script>
import Icon from '@iconify/css-svelte';
import '../../css/p/pgu9h472o.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="pgu9h472o"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:hexagon-circle-cross-line" {...props}></Icon>
