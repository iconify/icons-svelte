<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/s/sk6v-sbdi.css';
import '../../css/k/kqt7cyb5c.css';
import '../../css/p/pftzn40xz.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="sk6v-sbdi"/><rect class="kqt7cyb5c"/><path class="pftzn40xz"/><line x1="2.75" x2="21.25" y1="19.5" y2="19.5"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:letter-tiles" {...props}></Icon>
