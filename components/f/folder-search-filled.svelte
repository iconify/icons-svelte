<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/s/sc7kh8bnb.css';
import '../../css/q/qy0rfqv2p.css';
import '../../css/s/srjde3olc.css';
import '../../css/y/y5gsydb2d.css';
import '../../css/b/bd4o-q5fz.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="sc7kh8bnb"/><path class="qy0rfqv2p"/><path class="srjde3olc"/><path class="y5gsydb2d"/><path class="bd4o-q5fz"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:folder-search-filled" {...props}></Icon>
