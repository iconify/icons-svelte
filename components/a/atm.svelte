<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/e/eym9_0bts.css';
import '../../css/j/j-9-5xbil.css';
import '../../css/e/e-6ytzbao.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="eym9_0bts"/><line x1="5.5" x2="18.5" y1="9" y2="9"/><path class="j-9-5xbil"/><circle class="e-6ytzbao"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:atm" {...props}></Icon>
