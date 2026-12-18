<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/jx0p4fbya.css';
import '../../css/g/g3d6scb3j.css';
import '../../css/d/dixybqbpj.css';
import '../../css/p/pf6bw-f1k.css';
import '../../css/w/w0mi-ebqr.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="jx0p4fbya"><path class="g3d6scb3j"/><path class="dixybqbpj"/><path class="pf6bw-f1k"/><path class="w0mi-ebqr"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="biskit:bar-chart-grow" {...props}></Icon>
