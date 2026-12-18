<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/u/ufzrkr1ax.css';
import '../../css/y/yukx6eb0d.css';
import '../../css/b/bc9z2st7z.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="ufzrkr1ax"/><circle class="yukx6eb0d"/><path class="bc9z2st7z"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:story" {...props}></Icon>
