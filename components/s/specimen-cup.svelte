<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/r/rnxptdbtx.css';
import '../../css/i/ihe9ocm8l.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="rnxptdbtx"/><path class="ihe9ocm8l"/><line x1="9.5" x2="14.5" y1="12" y2="12"/><line x1="9.5" x2="13" y1="15.5" y2="15.5"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:specimen-cup" {...props}></Icon>
