<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/x/xvmsxzbfs.css';
import '../../css/o/o-x3hb8bn.css';
import '../../css/s/srdktobcp.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><circle class="xvmsxzbfs"/><path class="o-x3hb8bn"/><line x1="3.5" x2="10.5" y1="19.5" y2="19.5"/><path class="srdktobcp"/><line x1="13.5" x2="20.5" y1="19.5" y2="19.5"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:font-mono" {...props}></Icon>
