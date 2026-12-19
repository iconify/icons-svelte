<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/h/hzo300btg.css';
import '../../css/y/yukgyyblv.css';
import '../../css/z/zwpmbxwgr.css';
import '../../css/o/ouucciodx.css';
import '../../css/h/h5vbyi45t.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="hzo300btg"/><path class="yukgyyblv"/><path class="zwpmbxwgr"/><path class="ouucciodx"/><path class="h5vbyi45t"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:card-tick-2-twotone" {...props}></Icon>
