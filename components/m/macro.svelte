<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/f/fz9on2bwt.css';
import '../../css/b/b4gmjacvf.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="fz9on2bwt"/><line x1="12" x2="12" y1="14" y2="21"/><path class="b4gmjacvf"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:macro" {...props}></Icon>
