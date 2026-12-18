<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/v/vjftcgbyn.css';
import '../../css/r/r6c7-5biu.css';
import '../../css/c/c9qji7byt.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="vjftcgbyn"/><path class="r6c7-5biu"/><line x1="6.48" x2="6.48" y1="14.59" y2="19.25"/><line x1="11.11" x2="11.11" y1="15.49" y2="19.25"/><circle class="c9qji7byt"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:sheep" {...props}></Icon>
