<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/in1dviszv.css';
import '../../css/v/vf6begccg.css';
import '../../css/m/ms63jubmt.css';
import '../../css/p/pzx51acgb.css';
import '../../css/g/gju0utrqr.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="in1dviszv"><path class="vf6begccg"/><path class="ms63jubmt"/><path class="pzx51acgb"/><path class="gju0utrqr"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:bill" {...props}></Icon>
