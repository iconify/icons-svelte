<script>
import Icon from '@iconify/css-svelte';
import '../../css/b/bi12bsetm.css';
import '../../css/b/bwmb-18ir.css';
import '../../css/c/cq8ecy7ue.css';
import '../../css/h/h455-_b3h.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":135,"height":31};
const content = `<g class="bi12bsetm"><path class="bwmb-18ir"/><path class="cq8ecy7ue"/><path class="h455-_b3h"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="thesvg-color:maersk" {...props}></Icon>
