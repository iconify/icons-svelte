<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/n/nh234736g.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="nh234736g"/><line x1="4.5" x2="19.5" y1="15" y2="15"/><line x1="9" x2="15" y1="18.25" y2="18.25"/><line x1="8" x2="16" y1="7" y2="7"/><line x1="8" x2="13" y1="10.75" y2="10.75"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:page-footer" {...props}></Icon>
