<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/tczw_hbsg.css';
import '../../css/d/dotlpr6_r.css';
import '../../css/u/upl4gxbrr.css';
import '../../css/k/kabd1zxah.css';
import '../../css/g/gi_ujfbym.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="dotlpr6_r"/><path class="upl4gxbrr wm-a"/><path class="kabd1zxah wm-k"/><path class="gi_ujfbym wm-a"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:file-key-sketch" {...props}></Icon>
