<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/j/jrx2_4b2i.css';
import '../../css/s/sabb7lpbm.css';
import '../../css/b/bt50dhe6b.css';
import '../../css/x/x_jwp_bge.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="jrx2_4b2i"/><path class="sabb7lpbm"/><path class="bt50dhe6b"/><path class="x_jwp_bge"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:brush-4-broken" {...props}></Icon>
