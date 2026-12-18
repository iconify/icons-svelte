<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/a/ae2x3ldqu.css';
import '../../css/d/dgs-92b4v.css';
import '../../css/k/kxa4y4bmh.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="ae2x3ldqu"/><path class="dgs-92b4v"/><path class="kxa4y4bmh"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:theater-masks" {...props}></Icon>
