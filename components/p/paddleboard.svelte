<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/g/g_ia268qe.css';
import '../../css/h/hudrscbrc.css';
import '../../css/l/lv6ctubsx.css';
import '../../css/d/dw4wu9-wx.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><circle class="g_ia268qe"/><path class="hudrscbrc"/><rect class="lv6ctubsx"/><line x1="14.5" x2="16.85" y1="4.5" y2="13.5"/><path class="dw4wu9-wx"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:paddleboard" {...props}></Icon>
