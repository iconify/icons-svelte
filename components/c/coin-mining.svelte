<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/l/lwbb9uzld.css';
import '../../css/a/azpvbcbbw.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="lwbb9uzld"/><line x1="8.75" x2="3.5" y1="7.25" y2="12.5"/><circle class="azpvbcbbw"/><line x1="16.5" x2="16.5" y1="14.75" y2="18.25"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:coin-mining" {...props}></Icon>
