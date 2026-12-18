<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/e/e00ieabex.css';
import '../../css/p/ph8duvc0t.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="e00ieabex"/><circle class="ph8duvc0t"/><line x1="5.75" x2="8.25" y1="12" y2="12"/><line x1="12.75" x2="15.5" y1="12" y2="12"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:git-tag" {...props}></Icon>
