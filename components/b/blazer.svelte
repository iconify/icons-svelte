<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/i/i1mgxbc4v.css';
import '../../css/k/kevb38n8o.css';
import '../../css/u/u-h1a0bzr.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="i1mgxbc4v"/><path class="kevb38n8o"/><circle class="u-h1a0bzr"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:blazer" {...props}></Icon>
