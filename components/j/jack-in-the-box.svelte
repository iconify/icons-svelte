<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/u/u22tajpeb.css';
import '../../css/n/nyk14ybcw.css';
import '../../css/g/gris14b9v.css';
import '../../css/n/nb3v-3byy.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="u22tajpeb"/><path class="nyk14ybcw"/><circle class="gris14b9v"/><path class="nb3v-3byy"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:jack-in-the-box" {...props}></Icon>
