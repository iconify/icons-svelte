<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/r/rtum2dbvw.css';
import '../../css/v/vlfpssodi.css';
import '../../css/n/nr5-ms46u.css';
import '../../css/n/n8qr88bat.css';
import '../../css/i/ieivh34lm.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="rtum2dbvw"/><circle class="vlfpssodi"/><path class="nr5-ms46u"/><circle class="n8qr88bat"/><circle class="ieivh34lm"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:persona" {...props}></Icon>
