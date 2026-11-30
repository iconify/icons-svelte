<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/k/kluqwjbel.css';
import '../../css/w/ww21lfsnw.css';
import '../../css/g/g5fcbqbnu.css';
import '../../css/k/kt9pv4gud.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="kluqwjbel"/><path class="ww21lfsnw"/><path class="g5fcbqbnu"/><path class="kt9pv4gud"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:clock-arrow-left" {...props}></Icon>
