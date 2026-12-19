<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/h/h2jjbl4lv.css';
import '../../css/c/c4vw-q_cy.css';
import '../../css/h/htp186gwb.css';
import '../../css/j/j-mzfob-v.css';
import '../../css/x/xlred--di.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="h2jjbl4lv"/><path class="c4vw-q_cy"/><path class="htp186gwb"/><path class="j-mzfob-v"/><path class="xlred--di"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:microscope-broken" {...props}></Icon>
