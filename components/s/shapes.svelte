<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/l/lrf9-14do.css';
import '../../css/f/fpl-6y6ad.css';
import '../../css/a/a3wqs5bwn.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="lrf9-14do"/><circle class="fpl-6y6ad"/><rect class="a3wqs5bwn"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:shapes" {...props}></Icon>
