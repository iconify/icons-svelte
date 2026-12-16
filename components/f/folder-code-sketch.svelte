<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/tczw_hbsg.css';
import '../../css/a/a19f4mbcf.css';
import '../../css/n/n6s7t-hwg.css';
import '../../css/f/fxb8zzboq.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="a19f4mbcf"/><path class="n6s7t-hwg wm-k"/><path class="fxb8zzboq wm-a"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:folder-code-sketch" {...props}></Icon>
