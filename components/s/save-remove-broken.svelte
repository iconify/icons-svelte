<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/c/cfo38mbtx.css';
import '../../css/y/yszh21hre.css';
import '../../css/l/li9vc4b0i.css';
import '../../css/q/q6yonubkm.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="cfo38mbtx"/><path class="yszh21hre"/><path class="li9vc4b0i"/><path class="q6yonubkm"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:save-remove-broken" {...props}></Icon>
