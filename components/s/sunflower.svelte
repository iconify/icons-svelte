<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/w/wr5tnrb-a.css';
import '../../css/z/zls1_oujj.css';
import '../../css/p/pqf_ktbjb.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="wr5tnrb-a"/><circle class="zls1_oujj"/><line x1="12" x2="12" y1="15.5" y2="21"/><path class="pqf_ktbjb"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:sunflower" {...props}></Icon>
