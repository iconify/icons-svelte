<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/ft5dv1b6b.css';
import '../../css/j/juun-ro-h.css';
import '../../css/o/o9r8htrgf.css';
import '../../css/d/d7lqf9bkl.css';
import '../../css/n/nolwlh6pv.css';
import '../../css/u/uoo69gwqy.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><g class="juun-ro-h"><path class="o9r8htrgf"/><path class="d7lqf9bkl"/></g><path class="nolwlh6pv"/><path class="uoo69gwqy"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:bookmark-2-duotone" {...props}></Icon>
