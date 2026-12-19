<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/jx0p4fbya.css';
import '../../css/o/obavkqb6d.css';
import '../../css/l/l__ffqbyv.css';
import '../../css/c/c1hx6wb2h.css';
import '../../css/u/u40er6bba.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="jx0p4fbya"><g class="obavkqb6d"><path class="l__ffqbyv"/><path class="c1hx6wb2h"/></g><path class="u40er6bba"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:location-add-twotone" {...props}></Icon>
