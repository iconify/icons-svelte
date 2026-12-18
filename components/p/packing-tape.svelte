<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/u/ungkwibod.css';
import '../../css/g/g18m7um0o.css';
import '../../css/g/gte_chbla.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><circle class="ungkwibod"/><circle class="g18m7um0o"/><path class="gte_chbla"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:packing-tape" {...props}></Icon>
