<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/k/kbvc9kbty.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="kbvc9kbty"/><line x1="16.5" x2="21" y1="6.5" y2="7.75"/><line x1="16.5" x2="21" y1="10.25" y2="11.5"/><line x1="16.5" x2="21" y1="14" y2="15.25"/><line x1="16.5" x2="21" y1="17.75" y2="19"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:headlight" {...props}></Icon>
