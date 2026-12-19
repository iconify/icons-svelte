<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/h/hwnyug1tx.css';
import '../../css/e/ezsorxwvo.css';
import '../../css/r/rus8x7bib.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="hwnyug1tx"/><path class="ezsorxwvo"/><path class="rus8x7bib"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:document-like-broken" {...props}></Icon>
