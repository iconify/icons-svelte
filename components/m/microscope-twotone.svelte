<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/c/c3wxhjd4l.css';
import '../../css/c/c4vw-q_cy.css';
import '../../css/h/htp186gwb.css';
import '../../css/o/osvyombjx.css';
import '../../css/q/qszkj6xft.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="c3wxhjd4l"/><path class="c4vw-q_cy"/><path class="htp186gwb"/><path class="osvyombjx"/><path class="qszkj6xft"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:microscope-twotone" {...props}></Icon>
