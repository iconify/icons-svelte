<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/a/a70av4bke.css';
import '../../css/v/v3ui0bcvs.css';
import '../../css/w/w3_4ah0hn.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="a70av4bke"/><line x1="9.5" x2="16" y1="14.75" y2="7"/><circle class="v3ui0bcvs"/><path class="w3_4ah0hn"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:wiper" {...props}></Icon>
