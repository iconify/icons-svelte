<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/z/zpqeanbke.css';
import '../../css/q/qglsdwbfm.css';
import '../../css/v/vasg4w-gm.css';
import '../../css/x/x2sfcqbvg.css';
import '../../css/n/n-dhtrytr.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="zpqeanbke"/><path class="qglsdwbfm"/><path class="vasg4w-gm"/><path class="x2sfcqbvg"/><path class="n-dhtrytr"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:list-plus" {...props}></Icon>
