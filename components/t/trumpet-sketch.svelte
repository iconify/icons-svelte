<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/tczw_hbsg.css';
import '../../css/i/icmk_bc5x.css';
import '../../css/r/rql8wyb0r.css';
import '../../css/d/d88p1kgfk.css';
import '../../css/p/plnj_8bqj.css';
import '../../css/t/tt3qh4bvf.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="icmk_bc5x"/><path class="rql8wyb0r wm-k"/><path class="d88p1kgfk wm-a"/><path class="plnj_8bqj wm-k"/><path class="tt3qh4bvf wm-a"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:trumpet-sketch" {...props}></Icon>
