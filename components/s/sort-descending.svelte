<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/u/ug3z9lush.css';
import '../../css/k/k6nj2fbya.css';
import '../../css/g/gyhn2rx9u.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="ug3z9lush"/><path class="k6nj2fbya"/><path class="gyhn2rx9u"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:sort-descending" {...props}></Icon>
