<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/j/jzrh9bbgg.css';
import '../../css/j/j9imgsbml.css';
import '../../css/b/bin3bjb8z.css';
import '../../css/c/cu1elch6e.css';
import '../../css/r/r21_55bcr.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><line x1="3" x2="21" y1="12" y2="12"/><path class="jzrh9bbgg"/><line x1="12" x2="12" y1="21" y2="3"/><path class="j9imgsbml"/><circle class="bin3bjb8z"/><circle class="cu1elch6e"/><circle class="r21_55bcr"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:coordinate-plane" {...props}></Icon>
