<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/l/l3n6zudtz.css';
import '../../css/e/ezsorxwvo.css';
import '../../css/r/rus8x7bib.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="l3n6zudtz"/><path class="ezsorxwvo"/><path class="rus8x7bib"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:document-like" {...props}></Icon>
