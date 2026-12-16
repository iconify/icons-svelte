<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/tczw_hbsg.css';
import '../../css/k/kqsimob_r.css';
import '../../css/s/s5yxhqbrc.css';
import '../../css/y/yipfvmb5n.css';
import '../../css/x/xi1nvti3r.css';
import '../../css/x/xs2t7oorf.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="kqsimob_r"/><path class="s5yxhqbrc wm-k"/><path class="wm-k yipfvmb5n"/><path class="wm-a xi1nvti3r"/><path class="wm-s xs2t7oorf"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:door-lock-sketch" {...props}></Icon>
