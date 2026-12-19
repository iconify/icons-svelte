<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/ft5dv1b6b.css';
import '../../css/j/juun-ro-h.css';
import '../../css/o/odzswyzql.css';
import '../../css/d/d31tajs6u.css';
import '../../css/f/fhdzjib-j.css';
import '../../css/g/ghdhc9bxy.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><g class="juun-ro-h"><path class="odzswyzql"/><path class="d31tajs6u"/><path class="fhdzjib-j"/></g><path class="ghdhc9bxy"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:timer-duotone" {...props}></Icon>
