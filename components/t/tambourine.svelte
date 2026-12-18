<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/c/c-5kljtjr.css';
import '../../css/c/c9lsv7b7p.css';
import '../../css/b/bf-rfj44v.css';
import '../../css/v/vpf7fo44g.css';
import '../../css/q/qtlrvs3tm.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="c-5kljtjr"/><path class="c9lsv7b7p"/><circle class="bf-rfj44v"/><circle class="vpf7fo44g"/><circle class="qtlrvs3tm"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:tambourine" {...props}></Icon>
