<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/xn5eo9bqs.css';
import '../../css/c/c2u2kw6uq.css';
import '../../css/g/ghm0iobys.css';
import '../../css/o/ok2qltboz.css';
import '../../css/p/pj4wxwbjh.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="xn5eo9bqs"><path class="c2u2kw6uq"/><path class="ghm0iobys"/><path class="ok2qltboz"/><path class="pj4wxwbjh"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="matita:cherry" {...props}></Icon>
