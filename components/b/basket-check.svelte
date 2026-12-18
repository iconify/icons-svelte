<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/t/ta0tjobdr.css';
import '../../css/h/hgmq58j-w.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="ta0tjobdr"/><line x1="9.75" x2="9.75" y1="13.5" y2="17"/><path class="hgmq58j-w"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:basket-check" {...props}></Icon>
