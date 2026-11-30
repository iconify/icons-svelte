<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/b/bp40q4rof.css';
import '../../css/r/rjvkm9b_v.css';
import '../../css/c/c1si20bso.css';
import '../../css/p/pq4sehqmt.css';
import '../../css/e/ewzp9boys.css';
import '../../css/b/bcbvcub4z.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><rect class="bp40q4rof"/><path class="rjvkm9b_v"/><path class="c1si20bso"/><path class="pq4sehqmt"/><path class="ewzp9boys"/><path class="bcbvcub4z"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:whole-word-duotone" {...props}></Icon>
