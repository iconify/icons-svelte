<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/o/ok4k5fplu.css';
import '../../css/m/mcy1d9ynx.css';
import '../../css/c/c7mssqb1q.css';
import '../../css/a/a14rjhbhb.css';
import '../../css/p/pa_4e3bgz.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="ok4k5fplu"/><path class="mcy1d9ynx"/><path class="c7mssqb1q"/><path class="a14rjhbhb"/><path class="pa_4e3bgz"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:square-dashed-bottom-code" {...props}></Icon>
