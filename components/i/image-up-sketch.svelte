<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/tczw_hbsg.css';
import '../../css/b/bf0dfpb9s.css';
import '../../css/v/vvu5cw4sp.css';
import '../../css/f/f11dn1btk.css';
import '../../css/f/f8oaswzob.css';
import '../../css/f/f3mz84bws.css';
import '../../css/k/k1lau7bzz.css';
import '../../css/q/qwqp41npz.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="bf0dfpb9s"/><path class="vvu5cw4sp wm-k"/><path class="f11dn1btk wm-a"/><path class="f8oaswzob wm-s"/><path class="f3mz84bws wm-k"/><path class="k1lau7bzz wm-a"/><path class="qwqp41npz wm-s"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:image-up-sketch" {...props}></Icon>
