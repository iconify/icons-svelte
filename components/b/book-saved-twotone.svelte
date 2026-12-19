<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/o/ox91w_b_c.css';
import '../../css/f/fluf7fb9x.css';
import '../../css/l/lnzjt3oyf.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="ox91w_b_c"/><path class="fluf7fb9x"/><path class="lnzjt3oyf"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:book-saved-twotone" {...props}></Icon>
