<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/b/bkgbk7bzx.css';
import '../../css/q/qta37rrou.css';
import '../../css/o/opto_1bnm.css';
import '../../css/b/bd3z6hbgn.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="bkgbk7bzx"/><path class="qta37rrou"/><path class="opto_1bnm"/><path class="bd3z6hbgn"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:water-cycle" {...props}></Icon>
