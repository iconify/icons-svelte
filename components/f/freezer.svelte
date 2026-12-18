<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/c/cqgcq-bbf.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="cqgcq-bbf"/><line x1="2.75" x2="21.25" y1="11" y2="11"/><line x1="12" x2="12" y1="13.5" y2="18"/><line x1="13.95" x2="10.05" y1="14.63" y2="16.88"/><line x1="13.95" x2="10.05" y1="16.88" y2="14.63"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:freezer" {...props}></Icon>
