<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/tczw_hbsg.css';
import '../../css/k/k_-aedc4h.css';
import '../../css/f/fq170ub6j.css';
import '../../css/b/b8ayovb8q.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="k_-aedc4h"/><path class="fq170ub6j wm-k"/><path class="b8ayovb8q wm-a"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:panel-left-sketch" {...props}></Icon>
