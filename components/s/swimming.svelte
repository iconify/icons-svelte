<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/c/cadd8dbgn.css';
import '../../css/d/duw-7ibiz.css';
import '../../css/n/n2eaop0bt.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><circle class="cadd8dbgn"/><path class="duw-7ibiz"/><path class="n2eaop0bt"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:swimming" {...props}></Icon>
