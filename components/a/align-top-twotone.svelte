<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/b/bm50d4suk.css';
import '../../css/p/p0wnzob7s.css';
import '../../css/x/xcoxr1bib.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="bm50d4suk"/><path class="p0wnzob7s"/><path class="xcoxr1bib"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:align-top-twotone" {...props}></Icon>
