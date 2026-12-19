<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/jx0p4fbya.css';
import '../../css/t/tqe9rbcvk.css';
import '../../css/f/fj-6xh4wb.css';
import '../../css/w/w3q4w6f5k.css';
import '../../css/g/g-4v_6b-p.css';
import '../../css/a/ac9us2vuu.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="jx0p4fbya"><path class="tqe9rbcvk"/><g class="fj-6xh4wb"><path class="w3q4w6f5k"/><path class="g-4v_6b-p"/><path class="ac9us2vuu"/></g></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:strongbox-twotone" {...props}></Icon>
