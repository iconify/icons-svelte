<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/l/lgxd-lbdb.css';
import '../../css/b/bbq-2zb3p.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="lgxd-lbdb"/><line x1="8.75" x2="15.25" y1="14" y2="14"/><path class="bbq-2zb3p"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:size-guide" {...props}></Icon>
