<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/f/f2-unm56h.css';
import '../../css/q/qvfuwcsgi.css';
import '../../css/u/u53xnrbzn.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><circle class="f2-unm56h"/><path class="qvfuwcsgi"/><path class="u53xnrbzn"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:pacifier" {...props}></Icon>
