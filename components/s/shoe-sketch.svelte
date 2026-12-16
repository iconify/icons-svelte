<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/tczw_hbsg.css';
import '../../css/r/ralrf3zwf.css';
import '../../css/n/n3t6xqgwk.css';
import '../../css/x/xxc7kpb5g.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="ralrf3zwf wm-a"/><path class="n3t6xqgwk wm-k"/><path class="wm-a xxc7kpb5g"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:shoe-sketch" {...props}></Icon>
