<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/b/btp_izb5b.css';
import '../../css/s/s0x690b2c.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="btp_izb5b"/><path class="s0x690b2c"/><line x1="10.4" x2="13.6" y1="15.75" y2="15.75"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:blood-type" {...props}></Icon>
