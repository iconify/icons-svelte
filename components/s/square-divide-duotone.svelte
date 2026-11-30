<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/i/irrffbcbq.css';
import '../../css/f/fm3jhdoaf.css';
import '../../css/o/oxr82chux.css';
import '../../css/o/ogt60mbts.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="irrffbcbq"/><path class="irrffbcbq"/><path class="fm3jhdoaf"/><path class="oxr82chux"/><path class="ogt60mbts"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:square-divide-duotone" {...props}></Icon>
