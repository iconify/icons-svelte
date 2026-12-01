<script>
import Icon from '@iconify/css-svelte';
import '../../css/y/ys406ebli.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ys406ebli"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="tabler:irregular-polyhedron-filled" {...props}></Icon>
