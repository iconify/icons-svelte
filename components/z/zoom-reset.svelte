<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/j/jqm63dyww.css';
import '../../css/b/b8xp6ccmg.css';
import '../../css/t/tfcpqrbxr.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><circle class="jqm63dyww"/><line x1="16.2" x2="20.5" y1="16.2" y2="20.5"/><path class="b8xp6ccmg"/><path class="tfcpqrbxr"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:zoom-reset" {...props}></Icon>
