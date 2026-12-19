<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/ft5dv1b6b.css';
import '../../css/j/juun-ro-h.css';
import '../../css/z/z5wvwhbzp.css';
import '../../css/n/nmj0l5b7i.css';
import '../../css/n/non_rcc2v.css';
import '../../css/f/fjy8ivb-i.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><g class="juun-ro-h"><path class="z5wvwhbzp"/><path class="nmj0l5b7i"/></g><path class="non_rcc2v"/><path class="fjy8ivb-i"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:like-duotone" {...props}></Icon>
