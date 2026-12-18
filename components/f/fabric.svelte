<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/u/ud5w666tm.css';
import '../../css/y/y_0wxub0g.css';
import '../../css/f/f65akxb1g.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><circle class="ud5w666tm"/><circle class="y_0wxub0g"/><path class="f65akxb1g"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:fabric" {...props}></Icon>
