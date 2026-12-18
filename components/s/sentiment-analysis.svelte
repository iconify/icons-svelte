<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/j/jqm63dyww.css';
import '../../css/d/ds455ccmd.css';
import '../../css/c/c7u3dgbin.css';
import '../../css/f/f1ucjac5m.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><circle class="jqm63dyww"/><line x1="16.2" x2="20.5" y1="16.2" y2="20.5"/><circle class="ds455ccmd"/><circle class="c7u3dgbin"/><path class="f1ucjac5m"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:sentiment-analysis" {...props}></Icon>
