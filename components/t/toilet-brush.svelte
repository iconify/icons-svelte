<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/n/nvxi0kbsn.css';
import '../../css/f/fi3y9xt4m.css';
import '../../css/m/m_luc4bbd.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="nvxi0kbsn"/><rect class="fi3y9xt4m"/><line x1="12" x2="13.75" y1="9.5" y2="5.5"/><circle class="m_luc4bbd"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:toilet-brush" {...props}></Icon>
