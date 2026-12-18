<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/o/oc4494bbs.css';
import '../../css/e/elrot8bbp.css';
import '../../css/q/q1zoeachz.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="oc4494bbs"/><line x1="9" x2="17.5" y1="4" y2="4"/><path class="elrot8bbp"/><line x1="15" x2="6.5" y1="20" y2="20"/><path class="q1zoeachz"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:skew" {...props}></Icon>
