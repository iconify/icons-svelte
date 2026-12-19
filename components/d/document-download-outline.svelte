<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/h/h_iswu7sf.css';
import '../../css/d/di01z-bab.css';
import '../../css/g/g56bh1bhs.css';
import '../../css/j/jf55bgb_a.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="h_iswu7sf"/><path class="di01z-bab"/><path class="g56bh1bhs"/><path class="jf55bgb_a"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:document-download-outline" {...props}></Icon>
