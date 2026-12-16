<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/tczw_hbsg.css';
import '../../css/s/szh-tkrtn.css';
import '../../css/s/so5j3romr.css';
import '../../css/a/atb7ajbxt.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="szh-tkrtn"/><path class="so5j3romr wm-k"/><path class="atb7ajbxt wm-a"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:snowboard-sketch" {...props}></Icon>
