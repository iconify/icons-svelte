<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/tczw_hbsg.css';
import '../../css/c/c3k32-waj.css';
import '../../css/g/g8i6o_bir.css';
import '../../css/q/qata3ccnq.css';
import '../../css/p/pl6uhm4xz.css';
import '../../css/n/nprzhbu1m.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="c3k32-waj wm-k"/><path class="g8i6o_bir wm-k"/><path class="qata3ccnq wm-k"/><path class="pl6uhm4xz wm-k"/><path class="nprzhbu1m wm-k"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:avatar-dino-sketch" {...props}></Icon>
