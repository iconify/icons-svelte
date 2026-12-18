<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/y/ym0d7sb3t.css';
import '../../css/z/z3b00ubkl.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><line x1="3.5" x2="9" y1="3.5" y2="3.5"/><rect class="ym0d7sb3t"/><line x1="3.5" x2="9" y1="14" y2="14"/><path class="z3b00ubkl"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:form-alert" {...props}></Icon>
